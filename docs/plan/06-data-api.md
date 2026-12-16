# 6. 데이터 모델·API 스케치

[← 색인](PLAN.md)

## 6.1 데이터 모델 (Postgres + PostGIS)

```
user(id, email, name, home_locations jsonb[{lat,lng,radius_m}], settings jsonb, created_at)

trip(id, user_id→user, title, started_at, ended_at, cover_photo_id→photo,
     note, visibility enum(private|link), share_token, share_expires_at,
     reveal_location bool default false, created_at)

place(id, trip_id→trip, name, geom geography(Point,4326), geom_source enum(exif|manual|inferred),
      started_at, ended_at, note, cover_photo_id→photo, sort_order)

photo(id, trip_id→trip, place_id→place null, user_id,
      taken_at timestamptz, tz_offset_min, geom geography(Point) null,
      geom_source enum(exif|manual|inferred|none),
      width, height, content_sha256, thumbhash bytea(≈25B),
      status enum(uploading|processing|ready|failed), position int,
      created_at)

derivative(id, photo_id→photo, kind enum(thumb|reel|lite|full),
           format enum(webp|avif) default webp, width, height, bytes, content_hash,
           storage_key, created_at)
      UNIQUE(photo_id, kind, format)

upload_session(id, user_id, photo_id, parts jsonb, state, expires_at)

reel_bundle(id, place_id→place, tier enum(reel|lite), variant enum(private|public),
            frame_count (≤ 40), bytes, content_hash, storage_key, built_from_version, created_at, expires_at null)
      -- place.bundle_version, place.bundle_dirty_at: 사진 변경 시 갱신 → 재생성 잡(디바운스 30초). 새 번들 생성 후 이전 행은 expires_at = now()+7일

job(id, kind, dedupe_key UNIQUE, payload jsonb, run_at, attempts, locked_until, state)
      -- kind: derive_photo | build_bundle | cleanup. Postgres SKIP LOCKED 큐([05](05-architecture.md) 5.4절)
```

- 인덱스: `photo(trip_id, taken_at)`, `place` 및 `photo` 의 `GIST(geom)`, `photo(content_sha256, user_id)`.
- **원본 EXIF 는 저장하지 않음**: 필요한 `taken_at`/`geom` 만 컬럼으로 보관([03](03-journal.md) 3.4절).
- `derivative.storage_key` = `/{photo_id}/{kind}.{content_hash8}.{format}`; 불변 객체. `reel_bundle.storage_key` = `/b/{place_id}/{tier}.{hash8}.trb`(공개용은 `/b/pub/...`). 번들 포맷 `TRB1` 은 [08](08-image-bundle.md) 8.3절. **번들에는 GPS·촬영시각을 넣지 않습니다.** 번들에는 장소당 최대 40장(균등 샘플링, 대표 사진이 마지막)만 담깁니다.

## 6.2 API (REST, `/v1`, JSON)

| 메서드 | 경로 | 설명 |
|---|---|---|
| POST | `/auth/login`, `/auth/refresh` | 인증 |
| GET/POST | `/trips` | 목록/생성 |
| GET/PATCH/DELETE | `/trips/{id}` | 조회/수정/삭제 |
| **GET** | `/trips/{id}/map` | **지도 렌더용 경량 응답**: Place 배열 `{id,name,lat,lng,count,coverThumbUrl,coverPh,bundleUrl:{reel,lite},startedAt}` (사진 목록 미포함, 수 KB) |
| GET | `/places/{id}/flip?tier=reel\|lite` | **박스 넘기기 매니페스트**(선택적 — 번들 URL 은 `/trips/{id}/map` 응답에도 포함): `{frameCount, bundle:{url,bytes}, version, fallbackFrames:[{photoId, ph, urls:{lite,reel}}] (번들 준비 전에만)}` . 프레임 ThumbHash 는 번들 인덱스에 들어 있음 |
| GET | `/places/{id}/photos?cursor=` | **저널 뷰용 사진 목록**(박스 탭 후): 시간순 페이지네이션, 각 사진 `{id, ph, takenAt, w, h, urls:{thumb, full}, note}` |
| PATCH | `/places/{id}` | 이름·메모·대표사진·병합/분할 |
| POST | `/places/{id}/merge` | 다른 Place 와 병합 |
| POST | `/trips/{id}/uploads` | 업로드 세션 시작: 메타 배열(sha256, takenAt, lat/lng, w, h, bytes) → 중복 제외한 프리사인 URL(단일/멀티파트) 반환 |
| POST | `/uploads/{id}/complete` | 업로드 완료 통지 → 파생본 잡 큐잉 |
| GET | `/trips/{id}/photos?unlocated=true` | 위치 없는 사진 트레이 |
| PATCH | `/photos/{id}` | 위치·시간·Place 수동 지정, 일괄은 `/photos:batch` |
| DELETE | `/photos/{id}` | 삭제 |
| POST | `/trips/{id}/share` · DELETE | 공유 링크 생성·폐기, 옵션(위치 공개, 만료, 다운로드 허용) |
| GET | `/public/{token}/map`, `/public/{token}/places/{id}/photos` | 공개 열람(인증 불필요, 좌표는 프라이버시 규칙 적용). 번들 URL 은 지도 응답에 포함 |
| GET (SSE) | `/trips/{id}/events` | 파생본 처리 진행 이벤트 |
| POST | `/rum` | 클라이언트 성능 지표 수집 |

- 매니페스트·지도 응답은 `Cache-Control: private, max-age=60` + ETag, 공개 응답은 `public, s-maxage=300, stale-while-revalidate`(사진 수정 시 갱신 지연 허용). 번들 파일 자체는 해시 URL + `immutable` 이라 갱신은 지도 응답이 새 URL 을 가리키는 방식입니다.
- JSON 응답은 Brotli 압축, 번들(`.trb`)은 **압축하지 않음**(`no-transform`).
- 에러/페이징 규칙, OpenAPI 명세는 server 저장소 생성 시 이 문서에서 분리해 `docs/api/` 로 관리합니다.
