# 픽셀아트 게임 제작 노하우 아카이브

외부 자료(웹 문서, 유튜브 롱폼·숏폼, 인스타그램 릴스 등)에서 얻은 픽셀아트·게임 에셋 노하우를
**주제별로** 정리해 두고, 새 게임을 만들 때 Claude가 불러와 적용하기 위한 저장소입니다.

## 구조

| 폴더 | 내용 |
| --- | --- |
| `knowledge/` | 주제별 노하우. 출처가 달라도 같은 주제는 한 파일에 합칩니다. |
| `sources/` | 출처별 기록. 언제, 어떤 페이지를 읽었고 어디에 반영했는지. |
| `tools/` | 아카이브 규칙을 적용한 작업 도구. [스프라이트 시트 메이커](tools/sprite-sheet-maker/): 외부에서 받은 프레임을 시트 PNG·JSON·Godot .tres로 묶음. [PixelLab MCP](tools/pixellab-mcp/): Claude Code에서 PixelLab으로 에셋 생성 (`.mcp.json`). |

## 주제 목록

| 파일 | 언제 읽나 |
| --- | --- |
| [01-style-consistency.md](knowledge/01-style-consistency.md) | 해상도·팔레트·테마를 정하고 에셋 전체 톤을 맞출 때 |
| [02-prompting-and-iteration.md](knowledge/02-prompting-and-iteration.md) | AI로 스프라이트를 만들거나 수정할 때 (프롬프트, Edit vs Reference) |
| [03-animation.md](knowledge/03-animation.md) | 캐릭터·소품 애니메이션, 프레임 수, 키프레임, 여백 |
| [04-tilesets-and-textures.md](knowledge/04-tilesets-and-textures.md) | 오토타일(15/17/47피스), 플랫포머 타일, 무한 반복 텍스처 |
| [05-ui-kits.md](knowledge/05-ui-kits.md) | 메뉴·HUD 등 게임 UI 만들 때 (9-slice, 상태값) |
| [06-cleanup-and-editing.md](knowledge/06-cleanup-and-editing.md) | AI 스프라이트 후처리 (배경 제거, 외곽선, 떠돌이 픽셀) |
| [07-engine-import.md](knowledge/07-engine-import.md) | Unity / Godot 4 로 가져올 때 선명하게 보이게 하는 설정 |
| [08-spritecook-tool-reference.md](knowledge/08-spritecook-tool-reference.md) | SpriteCook 앱·API·Claude 플러그인을 실제로 쓸 때 |

## 새 게임 시작 체크리스트 (요약)

1. **시점 먼저 확정**: 사이드뷰(플랫포머) / 탑다운 / 아이소메트릭. 나중에 바꾸면 캐릭터를 처음부터 다시 만들어야 함.
2. **기준 해상도·타일 크기**: 16·32·64px 중 하나로 고정 (캐릭터도 비슷한 크기). 화면은 320×180 또는 640×360 + 정수배 확대.
3. **팔레트 색 수 고정**: 저해상도일수록 적게(4~16색), 128px 이상은 16색 이상.
4. **테마 문장 하나 작성**: 분위기·색·재질을 한 문단으로. 모든 에셋 생성에 재사용.
5. **기준 스프라이트(레퍼런스) 1장 확보** → 나머지는 이걸 Reference로 생성.
6. **엔진 설정**: Point/Nearest 필터, 압축 끔, 밉맵 끔, 픽셀 스냅, PPU = 타일 크기.

## 출처

- [SpriteCook Docs](sources/spritecook-docs.md) (2026-12-06 수집)
