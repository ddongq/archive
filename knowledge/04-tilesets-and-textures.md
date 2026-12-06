# 04. 타일셋 & 무한 반복 텍스처

## 오토타일이 필요한 이유

맵을 칠하면 같은 바닥을 여러 모양으로 그려야 한다: 직선 가장자리, 바깥 모서리, 안쪽 모서리, 한 칸짜리 섬. 하나라도 빠지면 타일이 만나는 곳에 이음새가 생긴다. **오토타일 세트는 이 모든 경우를 덮고, 엔진이 칠할 때 알맞은 조각을 자동으로 고른다.** [SC-tileset]

## 레이아웃 종류

| 레이아웃 | 구성 | 특징 |
| --- | --- | --- |
| **15피스 (dual grid)** | 4×4 시트에 15개 | 표준. 지형이 가장자리와 만나는 모든 경우를 15개로 커버. Godot dual grid, Unity dual grid 타일 |
| **17피스 베이스** | 17개 | **47피스 blob** 포맷으로 확장 가능. Tiled 터레인, Unity blob 타일 |
| **플랫포머 16세트** | 4×4 | 사이드뷰 벽·바닥 (풀 덮인 윗면 등). Godot "Match Sides" 터레인 |
| 아이소메트릭 | 2:1 다이아몬드 | 32 또는 64px |
| 헥사곤 | 15개 헥스 | 하나로 이어지는(seamless) 형태 / 보드게임처럼 테두리 있는(outlined) 형태 |

[SC-tileset, SC-api]

### 플랫포머 16세트 배치표 (Godot Match Sides)

T/R/B/L = 위/오른쪽/아래/왼쪽에 같은 지형이 연결됨. 좌표는 0부터.

| 행 \ 열 | 0 (없음) | 1 (R) | 2 (L+R) | 3 (L) |
| --- | --- | --- | --- | --- |
| 0 (B) | B | R+B | L+R+B | L+B |
| 1 (T+B) | T+B | T+R+B | T+L+R+B | T+L+B |
| 2 (T) | T | T+R | T+L+R | T+L |
| 3 (없음) | 없음 | R | L+R | L |

- 0–2행: 기둥/블록의 위·중간·아래 조각
- 3행: 한 칸 높이 떠 있는 발판 (외톨이 블록, 왼쪽·가운데·오른쪽 발판)

[SC-tileset]

## 타일 크기

- 픽셀아트 탑다운: 16 또는 32px
- 플랫포머: 16 / 32 / 64px
- 아이소메트릭·헥스: 32 또는 64px
- HD(디테일) 탑다운: 64–256px

[SC-tileset, SC-api]

## 가장자리(Edges) 두 가지

- **투명(Transparent)**: 지형을 빈 공간 위에 그림 → 다른 레이어 위에 얹는 용도
- **두 지형(Two surfaces)**: 지형 A가 지형 B를 만나는 형태 (풀↔물, 풀↔모래). 15피스에서만.

[SC-tileset]

## 프롬프트

재질만 설명하면 된다: "Mossy cobblestone dungeon floor", "cozy grass field", "wooden plank floor", "grass meeting sand". [SC-tileset]

## 검수: 엔진 열기 전에 맵에 칠해 보기

타일셋 테스터에서 빠르게 맵을 칠해 보면서 **벽, 틈, 한 칸짜리 섬**이 제대로 처리되는지, 어긋나는 조각이 없는지 확인. 무료 dual grid 템플릿/테스터: https://www.spritecook.ai/dual-grid-tileset-template [SC-tileset]

## 엔진별 내보내기

- **Godot**: `.tres` TileSet (15/17피스·플랫포머 16세트는 터레인 설정 포함, 15피스는 dual grid 헬퍼 씬 포함). TileMapLayer에 올리고 Terrains 탭에서 칠하기. 아이소메트릭은 아틀라스만 등록되므로 Tiles 탭에서 놓거나 터레인 직접 설정.
- **Tiled**: `.tsx` (17피스 → 47타일 확장 시 터레인 포함). Terrain Brush로 칠하기.
- **Unity**: `.unitypackage` 오토타일 (15피스 = dual grid, 17피스 = blob). Tile Palette에 넣고 칠하기.

[SC-tileset]

## 무한 반복(Seamless) 텍스처

- 왼쪽 가장자리 = 오른쪽, 위 = 아래가 맞도록. **2×2로 이어 붙여 검수**. [SC-textures]
- 예: "mossy stone wall", "sci-fi metal floor"
- **데칼(Decal)**: 다른 표면 위에 얹는 요소(핏자국, 흙 얼룩, 흩어진 낙엽)는 투명 배경으로 만든다. 예: "scattered autumn leaves". [SC-textures]
- 텍스처·배경은 배경 제거를 끄고 생성. [SC-backgrounds]

## 출처
SC-tileset, SC-textures, SC-backgrounds, SC-api (sources/spritecook-docs.md)
