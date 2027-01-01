# Project: Homepage 구현 계획

> The Odin Project — Advanced HTML and CSS 과정 최종 프로젝트(반응형 개인 홈페이지 포트폴리오)
> 원본 레슨: https://www.theodinproject.com/lessons/node-path-advanced-html-and-css-homepage

## 확정된 선택

- **콘텐츠 방향**: 시안 충실 더미 (Ashley Williams, Lorem ipsum, 컬러 스크린샷 플레이스홀더 그대로)
- **사진 소스**: Pexels 스톡 사진 (시안과 같은 인물 사진)
- **아이콘 방식**: 로컬 SVG 다운로드 (Devicon / Material Design Icons)
- **반응형 접근**: Desktop-first (레슨 저자 팁: 큰 섹션부터 위→아래로)
- **구현 범위**: TOP 필수만 (시안 재현 + 반응형 동작, 320–1,920px 무결성). 애니메이션/접근성 심화는 제외하고 추후 추가 가능 항목으로 보류

## 조사 근거

- 워크스페이스(`/home/junsoolee/repos/odin-homepage`)는 `README.md`(# odin-homepage)만 있는 초기 커밋 상태.
- 디자인 파일 3종을 다운로드해 직접 확인함 (`/tmp/opencode/odin-homepage-design/`: desktop 2880×5414, tablet 2048×7032, mobile 750×11444).
- 기존 커뮤니티 풀이들의 공통 패턴:
  - 브레이크포인트 2개 (예: 48rem / 64rem)
  - tablet 헤더는 사진을 `float`시켜 텍스트가 아래로 감싸지게 표현
  - About 섹션 DOM은 형제 구조(figure와 About 카드를 header 컨테이너의 자식으로 배치)로 확정 — 다수 풀이 패턴이며 desktop에서 사진 크기 기준이 컨테이너라 안정적
  - 인물 사진은 `srcset`으로 크기별 제공, 아이콘은 로컬 SVG 파일로 저장
  - webpack·JS 스크롤 애니메이션을 넣은 풀이도 있으나 TOP 범위 밖이라 제외하고 바닐라 HTML/CSS로 진행
- 아이콘 조달 검증:
  - MDI(`phone`, `email-outline`, `open-in-new`)는 jsdelivr `@mdi/svg`에서 정상 응답(200) 확인
  - Devicon `linkedin-plain`(단색) 확인. 단 `github/twitter-plain`은 jsdelivr 패키지 크기 제한(403)이 있어 Devicon GitHub 저장소에서 SVG 원본을 직접 받아 로컬 저장
- 카드 플레이스홀더 색상 샘플링 (desktop 시안 기준):
  - `#9e1c1c` 빨강, `#7c75ca` 보라, `#5e8f4d` 초록, `#c363b4` 분홍, `#d88f39` 주황, `#4ba2d2` 파랑
  - 배경 틸(teal): `#0891b2`
  - 참고: 카드 색상 순서는 디자인 파일마다 달라, desktop 시안 순서를 고정 기준으로 사용

## 예정 파일 구조

```
index.html
style.css            (CSS 변수 토큰 + 섹션별 주석 구분, 단일 파일)
assets/images/       (인물 사진 원본 + 크기별 버전)
assets/icons/        (github, linkedin, twitter, phone, email, open-in-new .svg)
README.md            (갱신: 개요, 라이브 링크, 에셋 크레딧)
```

## 구현 단계

### 1단계 — 뼈대와 토큰

- `index.html` + `style.css` 연결 확인
- viewport 메타 태그 추가 (`<meta name="viewport" content="width=device-width, initial-scale=1">`)
- 리셋: `box-sizing: border-box`, body/제목 여백 초기화 (Intermediate — Default Styles)
- `:root` 변수: 틸 색상 `#0891b2`, 그림자, 폰트 스택 (Custom Properties)
- Google Fonts 연결: 제목용 Playfair Display, 본문용 Roboto
- 시안 문구 그대로 더미 콘텐츠 배치:
  - About me Lorem ipsum 본문
  - Contact 주소 (1234 Random Road, Random Town, California 12345), 전화 555-555-5555, 이메일 ashleywilliams.is.not.real@gmail.com
  - 프로젝트 카드 6개 (이름/설명 반복 문구)

### 2단계 — 에셋 수집

- Pexels에서 시안과 유사 구성(검정 정장·안경 인물)의 사진 2장(헤더용, Contact용) 다운로드
  - 크기별 버전 생성 (예: 480 / 800 / 1200px) — `srcset`/`sizes` 대응용
- 아이콘 SVG 6종 다운로드 후 검정 단색으로 통일:
  - Devicon: `github`, `linkedin`, `twitter` (GitHub 원본 저장소에서 직접 수신)
  - MDI: `phone`, `email-outline`, `open-in-new` (외부 링크 아이콘)

### 3단계 — Desktop 레이아웃 (기준면, > 1200px)

기본 원칙 (Natural Responsiveness 레슨):

- 고정 너비/높이를 피하고 `max-width` 컨테이너(1200px 중앙 정렬) + flex/grid 사용
- 높이는 고정하지 않고 padding/min-height로 여유 확보

섹션별:

- **헤더**: 대각선 배경은 섹션 자체가 아닌 배경 레이어(예: `::before`)에 `clip-path: polygon()`을 걸어 겹친 사진의 그림자가 잘리지 않게 분리
- 형제 배치된 사진과 About 카드를 flex row로 나란히 두고, 겹침은 음수 마진/쌓임 순서로 구현, 그림자(`box-shadow`) 적용
- 이름 "Ashley Williams"는 사진 위에 `position: absolute`로 오버레이 (Positioning 레슨)
- About 카드 하단 우측에 소셜 아이콘 행 (GitHub/LinkedIn/X)
- **My work**: CSS Grid 3열, 카드 상단은 샘플링한 색상 플레이스홀더 박스, 제목 행에 GitHub·외부링크 아이콘
- **Contact**: 틸 배경 섹션 안에 좌측 텍스트 + 우측 사진 flex 배치, 사진은 `object-fit: cover`로 크롭

### 4단계 — Tablet (`max-width: 1200px`)

- 카드 그리드 2열로 전환
- 헤더 컨테이너를 block으로 전환한 뒤 사진을 `float: left`시켜 본문이 사진 아래로 감싸는 시안 형태 재현 (flex 아이템 상태에서는 float가 적용되지 않음)
- 이름은 사진 밖 배경 위 우측 상단으로 위치 이동 (absolute 기준점 = 헤더)
- Contact는 좌우 배치 유지

### 5단계 — Mobile (`max-width: 600px`)

- 카드 그리드 1열, "My work" 제목 중앙 정렬
- 헤더는 사진 위 / About 아래로 스택, 이름이 사진 하단에 두 줄로 겹침
- About 소셜 아이콘 중앙 정렬
- Contact는 텍스트 위 / 사진 아래로 스택, 사진은 화면 끝까지 붙는 전체 너비 배치 (음수 마진 등으로 컨테이너 패딩 상쇄)

### 6단계 — 검증

확인 너비: 1920 / 1440 / 1200 / 1024 / 768 / 600 / 375 / 320px

체크 항목:

- 가로 오버플로(스크롤) 없음
- tablet에서 float 텍스트 감싸짐 정상, 이름 위치 이상 없음
- 카드 열 개수 전환 (3 → 2 → 1) 정상
- 대각선 클립 배경 깨짐 없음, 사진 그림자 잘림 없음
- Contact 사진 스택/전체 너비 배치 정상
- 인물 사진: `srcset`/`sizes` + `object-fit` (얼굴 중심 크롭, `object-position`)으로 화면별 대응
- 참고: 브라우저 줌은 유효 해상도를 바꾸므로 미디어 쿼리 검증 시 줌 상태 확인 (Media Queries 레슨)

### 7단계 — 마무리

- README 갱신: 프로젝트 개요, GitHub Pages 라이브 링크, 에셋 크레딧 (Pexels 사진 작가, Devicon/MDI 아이콘 출처, Google Fonts)
- GitHub에 푸시하고 GitHub Pages로 배포
- (선택) 완료 후 코스 피드백 폼 제출 안내

## TOP 주제 매핑

| TOP에서 배운 것 | 이 프로젝트 적용 지점 |
|---|---|
| Natural Responsiveness | max-width 컨테이너, 고정 크기 지양, flex/grid |
| Media Queries | 1200px / 600px 브레이크포인트 2개 (max-width, desktop-first 캐스케이드 순서) |
| Responsive Images | `object-fit: cover` 크롭, `srcset` 크기별 사진 |
| Positioning (Intermediate) | 사진·카드·이름 겹침 오버레이 |
| Grid / Flexbox (Intermediate) | 카드 그리드 3→2→1열, 헤더/Contact flex |
| Custom Properties, CSS Units | 색상 변수, rem/% 단위 |
| SVG (Intermediate) | 로컬 아이콘 파일 |
| Default Styles (Intermediate) | 리셋 |

브레이크포인트 근거: Media Queries 레슨 가이드 — 모바일 ~600px 이하, 태블릿 ~600–1,200px, 데스크톱 그 이상. 미디어 쿼리는 2개로 제한.

## 리스크 / 주의점

- `clip-path`를 섹션에 직접 걸면 겹친 사진 그림자가 잘리므로 배경 레이어로 분리할 것
- tablet의 float + 이름 absolute 위치가 가장 깨지기 쉬운 지점 — 전용 검증 필요
- desktop-first이므로 `max-width: 1200px` 쿼리를 먼저, `max-width: 600px`를 나중에 선언해 캐스케이드 순서가 뒤집히지 않게 할 것
- 카드 색상 순서는 파일마다 다르므로 desktop 시안 순서를 기준으로 고정

## 보류 항목 (범위 외, 추후 추가 가능)

- Animation 섹션: 카드 hover 등 transition 효과 (위치 애니메이션은 성능 고려 필요)
- Accessibility 섹션: 시맨틱 구조 강화, 아이콘 링크 `aria-label`, alt 텍스트, 포커스 스타일, 명도비 감사
- Container queries (Media Queries 레슨에서 개요만 다룸, 필수 아님)
