# PixelLab MCP 연결

PixelLab 공식 MCP 서버(`https://api.pixellab.ai/mcp`)를 Claude Code에 연결해, 대화로 캐릭터·애니메이션·타일셋·UI를 생성한다. 120개 이상의 도구 목록: https://api.pixellab.ai/mcp/docs

## 설정 (저장소 루트 `.mcp.json`)

이 저장소에서 Claude Code를 열면 `pixellab` 서버를 자동으로 불러온다. 처음 한 번 "프로젝트 MCP 서버를 쓸지" 묻는 창이 뜨면 허용한다. 키는 파일에 적지 않는다.

- **클라우드 세션 (claude.ai/code)**: 키는 환경의 Network secrets(`api.pixellab.ai`)에 저장되어 있고 프록시가 요청에 붙인다. 따로 할 일 없음.
- **내 컴퓨터**: 키를 환경 변수로 둔다.
  ```bash
  export PIXELLAB_SECRET=...   # pixellab.ai 로그인 후 받은 시크릿
  ```
  또는 저장소와 상관없이 쓰려면 PixelLab 안내대로:
  ```bash
  claude mcp add pixellab https://api.pixellab.ai/mcp -t http -H "Authorization: Bearer YOUR_SECRET"
  ```

## 작업 흐름

1. README의 "새 게임 시작 체크리스트"로 시점·해상도·팔레트·테마를 먼저 정한다 (knowledge 01).
2. Claude에게 요청: 예) "32px 기사, 4방향, walk·attack 애니메이션 만들어서 assets/에 저장해줘"
   - 생성은 작업(job)으로 돌아가 몇 분 걸린다. 생성 도구가 job id를 돌려주고 `get_*`로 결과를 받는다.
3. 받은 프레임을 [스프라이트 시트 메이커](../sprite-sheet-maker/) 규칙(배경 제거, 아래 정렬, 안전 여백 3%, 한 줄 = 한 애니메이션)으로 시트와 엔진용 파일로 묶는다. PixelLab의 `export_asset(..., format="spritesheet")`도 있다.
4. 엔진 임포트 설정은 knowledge 07.

## 비용 확인

`get_balance` 도구로 남은 생성 횟수와 리셋일을 확인한다. 큰 작업 전에 먼저 물어보는 게 안전하다.
