# 01. 스타일 일관성: 해상도 · 팔레트 · 테마

> 게임 전체 에셋이 "한 게임"처럼 보이게 하는 기준값들. 게임 시작 시 가장 먼저 정한다.

## 핵심 규칙

1. **해상도는 프로젝트 전체에서 하나로 고정한다.** 같은 세트의 에셋은 같은 픽셀 크기·같은 설정으로 만든다. [SC-pixel-art, SC-image-settings]
2. **색 수도 프로젝트 전체에서 하나로 고정한다.** 팔레트를 섞으면 바로 티가 난다. [SC-color]
3. **분위기는 "테마" 문장으로 고정한다.** 매번 프롬프트에 분위기를 반복하지 말고, 한 문단짜리 테마를 정해 모든 생성에 붙인다. [SC-theme]
4. **기준 스프라이트 1장을 레퍼런스로 삼는다.** 좋은 결과물을 레퍼런스 라이브러리로 모아 두면 이후 생성이 계속 일관된다. [SC-advanced]

## 해상도 고르는 법

| 스프라이트 크기 | 느낌 / 용도 |
| --- | --- |
| 16–32px | 아주 레트로. 디테일 거의 없음. NES·게임보이 풍, 작은 아이콘 |
| 64px | 클래식 16비트. 얼굴·장비 표현 가능. (SpriteCook 기본값) |
| 128px | 모던 인디 픽셀아트. 보스, 초상화 |
| 256–512px | 건물, 배경 장면, 스플래시 아트 (그래도 실제 픽셀 그리드 위) |

- 레트로 게임은 16–32px, 모던 픽셀아트는 64–128px. [SC-image-settings]
- 대부분의 픽셀 게임은 16·32·64px 타일을 쓰고 캐릭터도 그 정도 크기. [SC-godot]
- 화면 기준 해상도는 320×180 또는 640×360 정도로 작게 잡고 정수배로 확대. [SC-godot, SC-unity]

## 팔레트(색 수) 고르는 법

| 색 수 | 시대감 |
| --- | --- |
| 4색 | 게임보이. 극도로 제한, 명암을 창의적으로 써야 함 |
| 8색 | NES 풍 8비트 |
| 16색 | SNES·제네시스 풍 16비트. 부드러운 그라디언트 가능 |
| 제한 없음 | 모던 픽셀아트, 또는 HD(디테일) 아트 |

- **해상도와 색 수는 같이 움직인다.** 저해상도(16–32px)는 적은 색이 잘 맞고, 128px 이상은 16색 이상이 아니면 납작해 보인다. [SC-color]
- 팔레트 적용 강도 3단계 (AI 생성 시 유용한 개념) [SC-color]
  - *지시(Instructions)*: 프롬프트에 색을 넣어 "노리게" 함 → 약간 벗어날 수 있음
  - *강제(Force)*: 생성 후 모든 픽셀을 팔레트의 가장 가까운 색으로 리매핑 → 정확
  - *자동(Automatic)*: 결과에서 주요 색 N개를 추출
  - → **최종 에셋은 Force(리매핑)로 통일**하는 게 안전.
- 유명 팔레트: PICO-8, DawnBringer 32. Lospec(.hex), GIMP/Aseprite(.gpl), JASC(.pal) 포맷으로 주고받음. [SC-pixel-editor]

## 테마 문장 작성법

짧은 테마("Medieval Fantasy")도 되지만, 긴 테마가 훨씬 강력하다. 좋은 테마는 아래를 담는다. [SC-theme, SC-generate]

- 장르·시점 (예: top-down dungeon crawler)
- 장소·분위기 (ancient underground temple, dark and mysterious)
- 재질 (moss-covered stone, crumbling architecture)
- 조명 (flickering torch light, dramatic shadows)
- **색 지배톤 + 포인트 색** (greenish-gray palette with gold accents)
- 디테일 소품 (cobwebs, vines, puddles)

테마를 정해 두면 개별 프롬프트는 "North wall", "Floor tile", "Pillar", "Door" 처럼 아주 짧아도 된다.

예시 테마 (원문 그대로):

> A top-down dungeon crawler set in an ancient underground temple. The atmosphere is dark and mysterious with moss-covered stone walls, crumbling architecture, and flickering torch light casting dramatic shadows. The dungeon has a greenish-gray color palette with accents of gold from ancient treasures. Water drips from the ceiling creating small puddles on the worn stone floors. Cobwebs hang in corners and vines creep through cracks in the walls.

## 픽셀아트 vs 디테일(HD) 아트

- 픽셀아트: 실제 그리드, 안티앨리어싱 없음, 제한 팔레트, 선명한 외곽선. "Pixel perfect" = 결과를 깨끗한 그리드에 스냅. [SC-pixel-art]
- 디테일 아트: 픽셀아트가 아닌 모든 것(셀셰이딩, 수채화, 3D 렌더 등). 스타일 키워드를 프롬프트에 직접 쓴다 ("oil painting style", "cel-shaded anime style"). 컨셉아트·홍보 이미지·초상화에 유용. [SC-detailed]

## 출처 약어
SC-* = SpriteCook Docs (sources/spritecook-docs.md). pixel-art, image-settings, color, theme, advanced, generate, pixel-editor, detailed, godot, unity 페이지.
