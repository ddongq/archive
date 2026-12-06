# 02. AI 스프라이트 프롬프트 & 반복 수정

> AI 생성 도구(SpriteCook 등)로 에셋을 만들 때의 프롬프트 요령과 작업 흐름.

## 프롬프트 원칙

- **짧고 구체적인 게 길고 모호한 것보다 낫다.** 대상 이름 → 중요한 디테일(들고 있는 것, 색, 포즈) 순서. [SC-how-to-use]
  - 예: "A knight with a sword and shield"
- **캐릭터는 실루엣 + 고유 특징 1–2개**에 집중. 긴 산문보다 낫다. [SC-generate]
  - 예: "Female protagonist, left arm fully chromed"
- 분위기·색감은 프롬프트가 아니라 **테마**에 넣는다 (01 참고).
- 시작 크기 약 128px, 캐릭터는 투명 배경. 한 세트는 설정 동일하게. [SC-generate]
- **조금씩 고친다.** 작은 프롬프트 수정만으로도 결과가 빠르게 바뀐다. [SC-generate]

## Edit vs Reference (가장 중요한 구분)

| | Edit (수정) | Reference (레퍼런스) |
| --- | --- | --- |
| 무엇을 | 기존 이미지를 직접 바꿈 | 이미지를 "스타일 가이드"로만 씀 |
| 결과 | 같은 캐릭터, 다른 포즈·옷·표정·색 | 완전히 다른 대상, 같은 화풍 |
| 쓸 때 | 포즈, 의상·장비 교체, 색·디테일 조정, 요소 추가/삭제 | NPC·적·동료 등 캐스트 확장, 아이템·적 "패밀리" |

[SC-advanced, SC-edit, SC-reference, SC-upload]

- Reference는 레퍼런스 이미지의 **픽셀 밀도, 팔레트, 셰이딩 방식, 비율**을 분석해 새 대상에 적용한다. [SC-advanced]
- Edit 예시 프롬프트: "Remove the hat", "Make the armor blue", "Make her look angry", "Add a crown". [SC-edit]
- 외부 이미지(손그림, 외주 스프라이트, 컨셉 스케치)도 업로드해서 Edit 또는 Reference로 쓸 수 있다. 투명 배경 이미지가 Edit에 잘 맞고, 화풍이 뚜렷한 이미지가 Reference에 잘 맞는다. [SC-upload]

## Edit 프롬프트 요령

- **지키고 싶은 특징을 프롬프트에 다시 적는다.** ("chrome arm" 등) 그래야 새 포즈에서도 유지된다. 특징이 사라지면 명시하고 다시 생성. [SC-advanced]
- **재질과 색을 구체적으로.** "armor" 대신 "sleek black polymer armor with cyan LED strips". [SC-advanced]

## 추천 작업 체인 (캐릭터 로스터 만들기)

1. 테마 설정 → 주인공 1장 생성 (기준 스프라이트)
2. 주인공을 **Edit** → idle, 전투 자세 등 포즈 변형
3. 각 포즈를 **Reference** → 같은 포즈의 다른 캐릭터들 생성
4. 모든 생성에 같은 해상도·테마 유지
5. 잘 나온 결과는 레퍼런스 라이브러리로 저장

[SC-advanced]

## 출처
SC-how-to-use, SC-generate, SC-advanced, SC-edit, SC-reference, SC-upload (sources/spritecook-docs.md)
