# 08. SpriteCook 도구 레퍼런스

> 일반 노하우(01–07)와 달리, SpriteCook 서비스를 직접 쓸 때 필요한 사실들. 가격·한도는 바뀔 수 있으니 쓰기 전에 다시 확인. (2026-12-06 기준)

## 무엇을 할 수 있나

- 픽셀아트/디테일 스프라이트, 캐릭터 + 애니메이션 세트, 단일 모션 애니메이션, 오토타일 타일셋, UI 키트, 무한 반복 텍스처, 배경 제거
- 내보내기: 스프라이트 시트, 애니메이션 WebP, GIF, PNG 프레임 (전 플랜). 유료 플랜은 Godot·Unity·Phaser·Roblox 패키지, 타일셋용 Tiled 파일 추가.
- 생성물 상업적 사용 가능 (기반 AI 모델 정책도 적용).

## Claude와 연결 (MCP 플러그인)

- Claude Code: `/plugin marketplace add SpriteCook/claude-plugin` → `/plugin install`
- Claude 데스크톱: Code 탭 ▸ Customize ▸ + ▸ Create plugin ▸ Add marketplace ▸ Add from a repository ▸ `github.com/SpriteCook/claude-plugin` ▸ Sync
- API 키 없이 SpriteCook 계정 로그인으로 연결. 에이전트가 필요한 에셋을 계획·생성해 프로젝트에 넣어 줌.
- 참고 영상: Letta Corporation 채널의 Godot 게임 제작 영상들 (https://www.spritecook.ai/videos)

## 크레딧 (대략)

| 작업 | 비용 |
| --- | --- |
| 신규 계정 | 30일마다 40 크레딧 무료 |
| 애니메이션 (Pixel Engine v1.1 / Frame Engine v1.1) | 20 |
| 애니메이션 (Pixel Engine v1.5) | 26 |
| 캐릭터 크리에이터 v1.1 | 첫 애니메이션 20, 추가 14 |
| 프레임 애니메이션 / 프레임 재생성 | 26 / 회 |
| 타일셋 (기본 모델) | 12 |
| 배경 제거 Basic / Pro | 1 (애니 2) / 2 (프레임당 2) |
| 손 편집(Pixel Editor), 슬라이싱, 9-slice, 내보내기 | 무료 |

- Free 플랜: 저장 에셋 10개 한도 (2026-12-14부터). 초과 시 기존 것은 유지되지만 새 생성이 막힘.

## 모델 선택

| 모델 | 용도 |
| --- | --- |
| Pixel Engine v1.1 | 픽셀아트 애니메이션 루프·걷기·idle. 짝수 2–16프레임 |
| Frame Engine v1.1 | 디테일 아트 애니메이션 루프. 짝수 2–24프레임 |
| Pixel Engine v1.5 | 픽셀·디테일 둘 다. 정밀하거나 특이한 1회성 동작. 3–16프레임 아무 수 |
| Pixel Engine Image v1 | 정확히 지정한 크기(16–128px)로 픽셀아트 이미지 생성, 배경 이미 제거. 텍스트 전용(레퍼런스 불가) |
| Nano Banana 2.1 (기본), GPT 계열 | 일반 이미지 생성. GPT는 low/medium/high 품질 |

## 애니메이트 입력 제한

- 픽셀아트: 한 변 최대 256px (v1.5는 320px), PNG
- 디테일: 256–2048px
- 가로세로 비율 2:1 이내

## API 요점 (https://api.spritecook.ai)

- 인증: `Authorization: Bearer sc_live_...`, 스코프 `generate` / `read_assets` / `read_credits`
- 주요 엔드포인트: `POST /v1/api/generate-sync`(권장), `/animate-sync`(권장), `/tilesets-sync`, `/remove-background`, `/characters`, `/assets/import`, `GET /v1/api/models`, `/tilesets/options`, `/credits`
- 전체 스펙: https://www.spritecook.ai/openapi.json
- generate 주요 파라미터: `prompt`(필수), `width`/`height`(기본 64), `pixel`, `pixel_perfect`, `bg_mode`(transparent/white/include), `theme`, `style`, `aspect_ratio`, `smart_crop_mode`(tightest/power_of_2), `mode`(assets/texture/ui), `colors`(hex 최대 64), `reference_asset_id`, `edit_asset_id`, `style_asset_ids`(최대 14), `outline_repair`
- animate 주요 파라미터: `asset_id`, `prompt`, `auto_enhance_prompt`(55단어 이하로 재작성; 정밀 제어 시 false), `model`, `output_frames`(기본 8), `output_format`(webp/gif/spritesheet), `removebg`(None/Basic/Pro), `edge_margin`(기본 6%), `vertical_align`(bottom/center), `seed`
- tileset 주요 파라미터: `prompt`, `style_mode`, `perspective`(topdown/platformer/isometric/hex), `piece_set`, `tile_size`, `edges`(transparent/two_surfaces), `force_colors`
- 한도: 키당 분당 30요청. 오류 402 크레딧 부족, 429 큐 가득.

## 프리셋

모델·비율·크기·팔레트·배경 설정·스마트 크롭·스타일 레퍼런스·픽셀 퍼펙트를 저장. **프롬프트와 테마는 저장되지 않음.** 레퍼런스 이미지가 들어간 프리셋을 공개하면 그 이미지도 공개됨.

## 출처
SpriteCook Docs 전체, 특히 api-docs, agents, saved-assets, preset, guide-create-character (sources/spritecook-docs.md)
