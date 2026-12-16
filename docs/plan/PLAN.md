# 여행릴 (travel-reel) 기획안

> 작성일: 2026-12-16 · 상태: 초안 v0.1 (CEO 검토 대기)
> 이 문서는 색인입니다. 상세 내용은 아래 파일로 나뉘어 있습니다.

## 한 줄 요약

여행 사진을 올리면 지도 위 **촬영 장소마다 마커**가 생기고, 마커를 누르면 사진이 **필름 릴처럼 "촤라라락" 넘어가며 상영**됩니다. 같은 데이터가 그대로 **여행 기록(저널)** 이 됩니다. 제품의 승부처는 **마커를 누른 뒤 첫 프레임이 뜨기까지의 체감 속도**이며, 이를 위해 이미지 파이프라인을 설계 1순위로 둡니다.

## 문서 구성

| 파일 | 내용 |
|---|---|
| [01-concept.md](01-concept.md) | 컨셉, 타깃, 사용자 스토리, MVP 범위 |
| [02-experience.md](02-experience.md) | 지도·마커·클러스터링, 릴 재생 상세(타이밍 곡선·제스처·시네마 모드) |
| [03-journal.md](03-journal.md) | 여행 기록, 자동 그룹핑, 공유·프라이버시 |
| [04-image-performance.md](04-image-performance.md) | **이미지 파이프라인·성능(핵심)**, 수치 목표, 측정 방법 |
| [05-architecture.md](05-architecture.md) | 아키텍처·스택 추천, 지도 사업자 비교, 비용, 저장소 분리 |
| [06-data-api.md](06-data-api.md) | 데이터 모델, API 엔드포인트 |
| [07-roadmap.md](07-roadmap.md) | 단계별 로드맵, 리스크, **CEO 확인 질문**, 출처 |

## 화면 시안 (Codex 생성 프로토타입, 비공개 참고용)

| 지도 + 마커 | 마커 탭: 사전 로딩 | 시네마 모드 재생 | 여행 타임라인 |
|---|---|---|---|
| ![지도](../refs/screens-2026-12-16/01-map.webp) | ![로딩](../refs/screens-2026-12-16/02-loading.webp) | ![릴](../refs/screens-2026-12-16/03-reel.webp) | ![저널](../refs/screens-2026-12-16/04-journal.webp) |

- 시안은 분위기·정보 구조 확인용입니다. 사진은 AI 생성물이며 실제 서비스 이미지가 아닙니다.
- 시안 2번의 `loading 12 / 38` 같은 영문 문구는 생성 결과 그대로이며, 실제 UI 문구는 한글로 통일합니다.

## 핵심 결정 요약 (추천안)

1. **Web-first PWA** (React + Vite) 로 MVP. 네이티브 앱은 사용량 확인 후 검토.
2. 지도는 **MapLibre GL JS + 벡터 타일**(Protomaps PMTiles를 R2에서 자체 서빙, 초기에는 OpenFreeMap 사용 가능). 장소명 검색·역지오코딩만 Kakao Local API 병행 검토.
3. 이미지는 **업로드 전 클라이언트 리사이즈(최장변 2560px, EXIF 위치 분리)** → 서버가 **AVIF/WebP 파생본 4종**을 사전 생성 → **Cloudflare R2 + CDN**, 해시 기반 immutable URL.
4. 릴은 MVP에서 **프레임별 이미지 + ThumbHash 플레이스홀더**. 영상 인코딩은 "공유용 MP4 내보내기"로 2단계에 도입.
5. 성능 목표: 4G에서 **탭 → 첫 프레임 p75 ≤ 1.0초**, 릴 1개 **전송량 ≤ 2MB**(40장 기준).

## 저장소 구성 (제안)

`travel-reel-docs`(현재), `travel-reel-web`(PWA), `travel-reel-server`(API + 이미지 워커). 상세는 [05-architecture.md](05-architecture.md).
