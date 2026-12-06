# 07. 엔진 임포트: 픽셀아트를 선명하게

> 엔진 기본값은 사진용이라 픽셀아트를 흐리게 만든다. 프로젝트 시작할 때 한 번에 설정.

## 공통 원칙

- 필터링: **Point / Nearest** (선형 보간 끄기)
- 압축: **끄거나 무손실** (VRAM 압축은 작은 스프라이트를 뭉갬)
- 밉맵: **끄기**
- 카메라·트랜스폼을 **정수 픽셀에 스냅** → 움직일 때 떨림·타일 사이 틈 방지
- 화면은 작은 기준 해상도(320×180, 640×360) + **정수배 확대**
- 텍스처 크기는 2의 거듭제곱(64, 128, 256…)이 엔진 친화적. 클리핑 방지 안전 여백도 같이. [SC-framing]
- 한 캐릭터의 프레임은 **한 장의 시트/아틀라스**에 모아 드로우콜 줄이기.

## Unity (6000.x)

| 항목 | 값 |
| --- | --- |
| Texture Type | Sprite (2D and UI) |
| Sprite Mode | Single / 시트는 Multiple |
| Filter Mode | **Point**, Aniso Disabled |
| Compression | **None** (Low는 눈으로 비교 후) |
| MipMaps | Disabled |
| Wrap | 캐릭터 Clamp, 타일 Repeat |
| Pixels Per Unit | **타일 크기와 동일** (16px 타일 → 16). 모든 스프라이트 같은 PPU |
| Packing | Sprite Atlas (몇 px 패딩) |

- 시트 슬라이스: Sprite Mode=Multiple → Sprite Editor → Slice → Grid By Cell Size (16×16, 32×32…) → Apply. 한 줄 선택해 씬으로 드래그하면 애니메이션 클립 생성.
- **Pixel Perfect Camera**: URP 2D Renderer면 메인 카메라에 추가 (Built-in은 2D Pixel Perfect 패키지). Assets PPU = 스프라이트 PPU, Reference Resolution = 기준 해상도, Upscale Render Texture(가장 깔끔) 또는 Pixel Snapping.
- 타일 사이 가는 선 → Point 필터 + 아틀라스 패딩 + Pixel Perfect Camera.
- 설정을 Preset(`PixelArt_Import`)으로 저장해 새 텍스처에 적용. SpriteCook 제공 프리셋: https://www.spritecook.ai/assets/downloadables/PixelArtImportSettings.preset

[SC-unity]

## Godot 4.x

| 위치 | 설정 |
| --- | --- |
| Project Settings ▸ Rendering ▸ Textures | **Default Texture Filter = Nearest**, Default Texture Repeat = Disable |
| Project Settings ▸ Rendering ▸ 2D ▸ Snap | **Snap 2D Transforms to Pixel, Snap 2D Vertices to Pixel = On** |
| Display ▸ Window ▸ Stretch | Mode = canvas_items, Aspect = keep, **Scale Mode = integer** (전체를 기준 해상도로 렌더하려면 Mode = viewport) |
| Import 독 | Compress Mode = Lossless, Mipmaps = Off, Fix Alpha Border = On (투명 가장자리 검은 테두리 방지) |

- Godot 4는 필터 옵션이 Import가 아니라 **프로젝트 설정/노드**에 있다. 일부만 흐리면 해당 노드의 Texture ▸ Filter = Nearest.
- 시트 → 애니메이션 3가지 방법
  1. **AnimatedSprite2D + SpriteFrames**: Add Frames from Sprite Sheet → 가로/세로 칸 수 → 프레임 선택. FPS 설정, idle·walk는 Loop. 한 줄 = 한 애니메이션. (캐릭터 애니메이션에 가장 빠름)
  2. **Sprite2D + Hframes/Vframes + AnimationPlayer**: 같은 타임라인에서 히트박스·사운드도 움직여야 할 때.
  3. **AtlasTexture**: 아이콘·소품을 한 이미지에 모아두고 영역만 잘라 씀. `.tres`로 저장해 재사용.
- 시트를 파일로 쪼갤 필요 없음.

[SC-godot]

## 출처
SC-unity, SC-godot, SC-framing (sources/spritecook-docs.md)
