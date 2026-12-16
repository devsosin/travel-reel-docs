# 여행릴 (travel-reel) 기획안

> 작성일: 2026-12-16 · 상태: **v0.2 (CEO 검토 반영, 2026-12-16)** — 결정 사항은 [07 §7.3](07-roadmap.md#73-결정-사항-2026-12-16-ceo-검토)
> 이 문서는 색인입니다. 상세 내용은 아래 파일로 나뉘어 있습니다.

## 한 줄 요약

여행 사진을 올리면 지도 위 **촬영 장소마다 마커**가 생기고, 마커를 누르면 사진이 **"촤라라락" 빠르게 넘어가며 재생**됩니다(분위기는 감성적·몽환적). 같은 데이터가 그대로 **여행 기록(저널)** 이 됩니다. 제품의 승부처는 **마커를 누른 뒤 첫 프레임이 뜨기까지의 체감 속도**이며, 이를 위해 이미지 파이프라인을 설계 1순위로 둡니다.

## 문서 구성

| 파일 | 내용 |
|---|---|
| [01-concept.md](01-concept.md) | 컨셉, 타깃, 사용자 스토리, MVP 범위 |
| [02-experience.md](02-experience.md) | 지도·마커·클러스터링, 릴 재생 상세(타이밍 곡선·제스처·몽환 모드) |
| [03-journal.md](03-journal.md) | 여행 기록, 자동 그룹핑, 공유·프라이버시 |
| [04-image-performance.md](04-image-performance.md) | **이미지 파이프라인·성능(핵심)**, 수치 목표, 측정 방법 |
| [05-architecture.md](05-architecture.md) | 아키텍처·스택 추천, 지도 사업자 비교, 비용, 저장소 분리 |
| [06-data-api.md](06-data-api.md) | 데이터 모델, API 엔드포인트 |
| [07-roadmap.md](07-roadmap.md) | 로드맵, 리스크, **결정 사항·새 확인 질문**, 출처 |
| [08-image-bundle.md](08-image-bundle.md) | **이미지 번들(릴 팩)·변환 파이프라인 재검토**(CEO 제안 평가, `TRB1` 포맷, Rust 변환 스택) |

## 화면 시안 (Codex 생성 프로토타입, 비공개 참고용)

| 지도 + 마커 | 마커 탭: 사전 로딩 | 몽환 모드 재생 | 여행 타임라인 |
|---|---|---|---|
| ![지도](../refs/screens-2026-12-16/01-map.webp) | ![로딩](../refs/screens-2026-12-16/02-loading.webp) | ![릴](../refs/screens-2026-12-16/03-reel.webp) | ![저널](../refs/screens-2026-12-16/04-journal.webp) |

- 시안은 분위기·정보 구조 확인용입니다. 사진은 AI 생성물이며 실제 서비스 이미지가 아닙니다.
- 시안 2번의 로딩 화면은 번들(`head`) 스트리밍 진행 상태를 가정합니다. 시안 03 은 몽환 모드로 재생성했고(2026-12-16), 01·04 는 파스텔 톤이 새 방향과 맞아 유지했습니다.

## 핵심 결정 요약 (v0.2)

1. **Web-first PWA** (React + Vite) 로 MVP. 네이티브 앱은 사용량 확인 후 검토. 로그인은 **카카오·네이버·구글**.
2. **서버는 Rust + axum + PostgreSQL(PostGIS)** (CEO 결정). 이미지 변환은 `libvips` 크레이트, 잡 큐는 Postgres `SKIP LOCKED` 직접 구현(`apalis-postgres` 는 유지 중인 대안, `sqlxmq` 는 비추천). [05](05-architecture.md)
3. 지도는 **MapLibre GL JS + 벡터 타일**(Protomaps PMTiles 를 R2 에서 자체 서빙, 초기에는 OpenFreeMap). 한국어 장소명 보완에 Kakao Local API 검토.
4. **시각 방향: 감성적·몽환적**(극장·필름 프레임 연출 폐기). 부드러운 빛·글로우·빛 번짐·소프트 크로스페이드·트레일, "촤라라락" 속도 곡선 유지. 효과는 CSS/캔버스로만, 추가 에셋 ≤ 5KB. [02](02-experience.md)
5. **이미지: 클라이언트 리사이즈(최장변 2048px, WebP/JPEG 폴백) 필수 → 서버 검증·WebP 파생본(thumb/lite/reel/full) → 장소·티어별 스트리밍 번들(`TRB1`, head/tail, 무압축) 을 CDN 에서 1~2개 파일로 수신.** 번들의 이득은 압축이 아니라 요청·캐시 키·프리페치 단순화입니다(이미 압축된 이미지에 gzip 적용 시 +0.02%, 측정). AVIF 는 Stage 0 측정 후 후속. [08](08-image-bundle.md)
6. 성능 목표(완화됨): 4G **탭 → 첫 선명 프레임 p75 ≤ 1.5초**(프리페치 적중 시 ≤ 0.4초), 릴 전송량 `lite` ≤ 1.6MB / `reel` ≤ 3.2MB(40장, WebP), **재생 멈춤 0회**. [04](04-image-performance.md)
7. MP4 내보내기는 **2단계로 승인**. 공유·프라이버시 기본값은 위치 숨김.

## 저장소 구성 (제안)

`travel-reel-docs`(현재), `travel-reel-web`(PWA), `travel-reel-server`(Rust API + 이미지 워커 + 번들 조립). 상세는 [05-architecture.md](05-architecture.md).
