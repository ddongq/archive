# 스프라이트 시트 메이커

PixelLab 등 외부 사이트에서 받은 픽셀아트 프레임을 스프라이트 시트로 묶는 브라우저 도구. `index.html` 한 파일이며 설치 없이 브라우저로 열면 된다. 이미지는 브라우저 안에서만 처리된다.

- 온라인 버전: https://claude.ai/artifact/RE3zDdWdZhCJLJ6F6fcuNd (만든 사람만 볼 수 있음, 공유는 claude.ai에서)
- 로컬: `index.html`을 브라우저로 열기. 로컬에서는 `.tres`도 그대로 내려받아진다.

## 입력

- PNG 프레임 여러 장: 파일 이름의 숫자 순서로 정렬
- 스트립·시트 한 장: "가로/세로 칸 수"를 넣으면 잘라서 가져옴 (빈 칸 건너뜀)
- GIF·움직이는 WebP: 프레임별로 풀고 FPS 자동 설정 (ImageDecoder 지원 브라우저: Chrome·Edge·Firefox)
- 끌어다 놓기, 파일 선택, Ctrl+V 붙여넣기

## 처리 (아카이브 규칙 적용)

| 처리 | 기본값 | 근거 |
| --- | --- | --- |
| 배경색 지우기 | 왼쪽 위 픽셀 색 (불투명일 때만), 오차 8 | 06: 애니메이션은 회색 매트(#808080) 위에 렌더링 |
| 알파 컷오프 | 96 / 255 | 06 |
| 투명 여백 잘라내기 | 켬 | 03 |
| 정렬 | 아래-가운데 (발 = 바닥선) | 03 |
| 안전 여백 | 3% | 03, 07 |
| 프레임마다 정렬 | 애니메이션별 선택 | 03: 1–2px 흔들림 보정. 점프처럼 위치가 움직이는 동작은 끄기 |
| 배치 | 시트의 한 줄 = 애니메이션 하나 | 07: Godot AnimatedSprite2D |

셀 크기는 2의 거듭제곱 맞춤이나 직접 지정도 가능하다.

## 출력

- 시트 PNG
- JSON: Phaser 아틀라스(JSON Hash) 형식 + `meta.frameTags`(애니메이션 구간, fps, loop) + `meta.cell`
- Godot 4 `.tres` SpriteFrames: PNG를 같은 폴더(`res://`)에 두고 AnimatedSprite2D에 연결
- Unity 안내: Sprite Mode Multiple, Grid By Cell Size 값

엔진 쪽 설정(Point 필터, 압축·밉맵 끔, 픽셀 스냅)은 `knowledge/07-engine-import.md` 참고.
