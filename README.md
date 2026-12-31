# 정재윤 교수 홈페이지

주소: https://jjyjung.github.io

목록은 모두 `_data` 폴더의 CSV 파일에 있습니다. CSV를 고쳐 저장(Commit)하면 1~2분 뒤 홈페이지에 반영됩니다.

## 어떤 파일을 고치나요

| 홈페이지에서 보이는 곳 | CSV 파일 |
|---|---|
| Publication: 국제 학술지 | `journals_international.csv` |
| Publication: 국제 학술대회 | `conferences_international.csv` |
| Publication: 국내 학술지 | `journals_domestic.csv` |
| Publication: 국내 학술대회 | `conferences_domestic.csv` |
| Research: 과제 | `projects.csv` |
| Research: 초청 강연 | `talks.csv` |
| Research: 저서 | `books.csv` |
| Research: 기술이전 | `technology_transfer.csv` |
| Research: 특허 | `patents.csv` |
| About Me: 학력 | `education.csv` |
| About Me: 경력 | `experience.csv` |
| About Me: 학회 회원과 이사 | `memberships.csv` |
| About Me: 편집위원 | `editorial_boards.csv` |
| About Me: 학술대회 활동 | `conference_activities.csv` |
| About Me: 수상 | `awards.csv` |
| Link | `links.csv` |

소개글은 `professor.html`, 연구 관심분야는 `research.html` 맨 아래에 있습니다.

## 입력 규칙

- 홈페이지에는 CSV에 적힌 순서대로 나옵니다. 새 항목은 제목 줄 바로 아래에 넣으세요.
- 첫 줄의 열 이름은 바꾸지 마세요. 해당 없는 칸은 비워 두면 됩니다.
- 논문의 `authors`: 연구실 구성원은 `_Minjong Shin_`처럼 밑줄 문자로 감싸면 밑줄이 그어집니다. 교신저자는 이름 뒤에 `*`를 붙입니다.
- 논문의 `index`: `**IF=14.9**`처럼 별표 두 개로 감싸면 굵게 나옵니다.
- 논문의 `year`: 엑셀에서 정렬하고 거르기 위한 열이며 화면에는 나오지 않습니다. 화면의 연도는 `details`에 적습니다.
- 논문의 `pdf`: 직접 올리는 PDF는 `paper` 폴더에 넣고 `/paper/파일이름.pdf`라고 적습니다. 다른 사이트의 PDF는 주소 전체를 적습니다.
- 과제의 `ongoing`: 진행 중이면 `Y`(굵게 표시), 끝나면 비웁니다.
- `experience.csv`와 `memberships.csv`의 `group`: 번호가 바뀌는 곳에 빈 줄이 들어갑니다.
- `period`나 `date`에 연월만 적을 때는 `2019.10.`처럼 끝에 점을 붙이세요. 점이 없으면 엑셀이 숫자로 보고 `2019.1`로 바꿉니다. 끝의 점은 화면에 나오지 않습니다.

## 고치는 방법

**GitHub에서 바로**: `_data`의 CSV를 열고 연필 아이콘을 눌러 고친 뒤 **Commit changes**를 누릅니다. 쉼표가 들어간 칸은 큰따옴표로 감싸야 합니다.

**엑셀로**: CSV를 내려받아 고치고, 저장할 때 형식을 **CSV UTF-8(쉼표로 분리)** 로 고릅니다. 그런 다음 `_data` 폴더에서 **Add file > Upload files**로 같은 이름으로 올립니다. 그냥 "CSV"로 저장하면 한글이 깨지거나 홈페이지가 갱신되지 않습니다.
