# 🍒 쌍둥이 체리 포트폴리오

활발한 모습과 수줍은 모습, 두 가지 성격을 가진 체리 쌍둥이 캐릭터가 저를 소개하는 반응형 포트폴리오 웹사이트입니다.
외부 라이브러리 없이 **순수 HTML / CSS / JavaScript**만으로 만들었습니다.

- 배포 URL: https://cherry5525.github.io/1-1_Portfolio/
- 저장소: https://github.com/cherry5525/1-1_Portfolio

## 스크린샷

| 데스크톱 | 모바일 | 다크 모드 |
|---|---|---|
| ![데스크톱 화면](images/screenshot-desktop.png) | ![모바일 화면](images/screenshot-mobile.png) | ![다크 모드 화면](images/screenshot-dark.png) |

## 사용 기술

- HTML5 (시맨틱 태그: `header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3 (CSS 변수, Flexbox, Grid, Media Query, transition, animation)
- JavaScript ES6+ (화살표 함수, 템플릿 리터럴, 구조분해 할당, `map` / `filter` / `forEach`, `async/await`)
- GitHub REST API
- Formspree (문의 폼 이메일 전송)
- GitHub Pages (배포)

## 주요 기능

### 반응형 레이아웃
- 모바일 퍼스트로 작성했고, 브레이크포인트는 **768px(태블릿)**, **1024px(데스크톱)** 입니다.
- 네비게이션은 Flexbox, Projects 카드는 Grid(`auto-fit`, `minmax(250px, 1fr)`)로 구현했습니다.
- 모바일에서는 네비게이션 메뉴가 숨겨지고 햄버거 버튼(☰)이 나타납니다. 768px 이상에서는 버튼이 사라지고 메뉴가 가로로 펼쳐집니다.

### 인터랙션
- **다크 모드**: 토글 버튼으로 전환하며, 선택한 테마를 `localStorage`에 저장해 새로고침 후에도 유지합니다. (보너스) 직접 고른 적이 없으면 시스템 설정을 따릅니다.
- **햄버거 메뉴**: 모바일에서 버튼을 클릭하면 메뉴가 나타나고, 다시 클릭하면 사라집니다. (`classList.toggle('active')`)
- **부드러운 스크롤**: 메뉴 클릭 시 해당 섹션으로 부드럽게 이동합니다.
- **스크롤 애니메이션**: Intersection Observer로 섹션이 화면에 들어올 때 서서히 나타납니다.
- **네비게이션 스타일 변경**: 스크롤이 60px 이상이면 네비게이션 배경색이 바뀝니다.
- **맨 위로 버튼**: 스크롤이 300px 이상이면 버튼이 나타나고, 클릭하면 맨 위로 부드럽게 이동합니다.
- **폼 유효성 검사**: 이름, 이메일, 메시지 필수 입력과 이메일 형식을 검사하고, 에러 메시지를 입력칸 아래에 표시합니다.
- **폼 실제 전송 (보너스)**: 검사를 통과하면 Formspree로 전송되어 이메일로 전달됩니다. 전송 중에는 버튼이 비활성화되고, 성공/실패 메시지를 표시합니다.
- **타이핑 효과 (보너스)**: Hero 제목이 한 글자씩 나타납니다. 운영체제에서 "동작 줄이기"를 켠 사용자에게는 효과 없이 바로 보여 줍니다.

### 접근성
- 키보드로 이동할 때 포커스 위치가 보이도록 `:focus-visible` 스타일을 적용했습니다.
- 모바일 메뉴는 링크를 누르거나 `Esc` 키를 누르면 닫히고, 버튼의 `aria-expanded`와 `aria-label`이 상태에 맞게 바뀝니다.
- 폼의 에러 메시지는 `aria-describedby`로 입력칸과 연결하고, `aria-invalid`로 오류 상태를 알립니다.
- 운영체제에서 "동작 줄이기"를 켠 사용자에게는 스크롤 애니메이션과 부드러운 스크롤, 타이핑 효과를 적용하지 않습니다.

### GitHub API 연동
- `fetch`와 `async/await`로 저장소 목록을 가져와 카드로 렌더링합니다.
- 4가지 상태를 UI로 표현합니다.
  - 로딩: 스피너와 "로딩 중..."
  - 성공: 저장소 카드 목록
  - 에러: "프로젝트를 불러올 수 없습니다." + 다시 시도 버튼
  - 빈 상태: "표시할 프로젝트가 없습니다."
- (보너스) 언어별 필터: 버튼을 누르면 `array.filter()`로 해당 언어의 저장소만 표시합니다.
- 처음에는 저장소 4개만 표시하고, **더보기** 버튼을 누르면 전체를 보여 줍니다. (`slice`) 다시 누르면 접힙니다.

#### Projects 상태별 화면

| 로딩 | 에러 | 빈 상태 |
|---|---|---|
| ![로딩 상태](images/state-loading.png) | ![에러 상태](images/state-error.png) | ![빈 상태](images/state-empty.png) |

에러 상태는 존재하지 않는 아이디로 요청해서, 빈 상태는 응답 데이터를 빈 배열로 바꿔서 확인했습니다. 로딩 상태는 개발자도구의 네트워크 속도 제한(3G)으로 확인했습니다.

## 기준값

| 동작 | 기준값 | 코드 위치 |
|---|---|---|
| 네비게이션 배경 변경 | 스크롤 **60px** 이상 | `js/main.js`의 `NAV_SCROLL_LIMIT` |
| 맨 위로 버튼 표시 | 스크롤 **300px** 이상 | `js/main.js`의 `TOP_BTN_LIMIT` |
| 스크롤 등장 애니메이션 | Intersection Observer `threshold` **0.2** | `js/main.js`의 `REVEAL_THRESHOLD` |
| 타이핑 효과 속도 | 한 글자당 **100ms** | `js/main.js`의 `TYPING_SPEED` |

## 보너스 과제 구현 내역

| 보너스 | 구현 여부 | 구현 방식 |
|---|---|---|
| 프로젝트 필터링 | 완료 | `array.filter()`로 언어별 저장소 표시 |
| 타이핑 효과 | 완료 | `setInterval`과 `slice`로 Hero 제목을 한 글자씩 표시 |
| 폼 실제 전송 | 완료 | Formspree에 `fetch`로 POST 전송 |
| 시스템 다크 모드 감지 | 완료 | `prefers-color-scheme`로 시스템 설정 감지 (직접 선택한 값이 우선) |

## 상태 → 렌더링 흐름

이 프로젝트는 "사용자 이벤트 → 상태 변경 → 화면 업데이트" 구조로 동작합니다.

1. **다크 모드**: 토글 클릭 → `data-theme` 값 변경 → CSS 변수가 바뀌어 전체 색상 변경
2. **GitHub API**: 페이지 로드 / 다시 시도 클릭 → `state.status` 변경(loading, success, error) → `render()`가 Projects 영역을 다시 그림
3. **폼 검증**: 입력 / 제출 → 필드별 유효성 결과 → 에러 메시지와 `invalid` 클래스 표시/숨김
4. **언어 필터**: 필터 버튼 클릭 → `state.filter` 변경 → 카드 목록 변경
5. **더보기**: 더보기 버튼 클릭 → `state.showAll` 변경 → 표시 카드 수 변경 (필터를 바꾸면 다시 4개부터)

## 배포

GitHub Pages로 배포했습니다.

- 배포 URL: https://cherry5525.github.io/1-1_Portfolio/
- 설정: 저장소 Settings → Pages → Source `Deploy from a branch`, Branch `main` / `/ (root)`

배포된 주소에서 반응형 레이아웃, 인터랙션, GitHub API 연동, 폼 유효성 검사와 전송이 모두 동작하는 것을 확인했습니다.

## 로컬 실행 방법 (개발용)

1. 저장소를 내려받습니다.
   ```bash
   git clone https://github.com/cherry5525/1-1_Portfolio.git
   ```
2. VS Code로 폴더를 열고 **Live Server** 확장으로 `index.html`을 실행합니다.

단순히 사이트를 보려면 위의 배포 URL로 접속하면 됩니다.

## 폴더 구조

```
1-1_Portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── images/
│   ├── hero-twins.png
│   ├── hero-hwalbal.png
│   ├── about-sujub.png
│   ├── screenshot-*.png
│   └── state-*.png
└── README.md
```

## 과제 목표와 학습 정리

---

### 1. 시맨틱 태그

**정의** — 태그 이름 자체가 콘텐츠의 역할·의미를 나타내는 HTML 태그입니다. `<div>`는 그저 "상자"지만 `<header>`는 "페이지 상단 영역"이라는 뜻을 담고 있습니다.

**이점**
- 스크린리더 같은 보조 기기가 페이지 구조를 파악해 사용자에게 올바르게 전달합니다.
- 검색엔진이 각 영역의 역할을 이해해 SEO에 유리합니다.
- 코드를 읽는 사람도 태그만 보고 어느 영역인지 한눈에 알 수 있습니다.

**이 프로젝트에서 사용한 위치**

| 태그 | 역할 | 코드 위치 |
|------|------|-----------|
| `<header>` | 페이지 상단 — 로고 + 네비게이션 | `index.html:11` |
| `<nav>` | 주 메뉴 링크 모음 | `index.html:12` |
| `<main>` | 페이지의 핵심 콘텐츠 영역 | `index.html:28` |
| `<section>` | 주제별 구획 (Hero, About, Skills, Projects, Contact) | `index.html:29,41,64,73,78` |
| `<article>` | 독립적으로 재사용 가능한 콘텐츠 (프로필 카드, 저장소 카드) | `index.html:46,54`, `js/main.js:124` |
| `<footer>` | 페이지 하단 — 저작권, 소셜 링크 | `index.html:110` |

**`<section>` vs `<article>` 선택 기준**
- `<section>` — 페이지 안에서 하나의 주제로 묶이는 구획. 단독으로 뽑아 다른 곳에 옮기면 의미가 불분명해집니다.
- `<article>` — 그 자체로 독립된 콘텐츠. 단독으로 뽑아도 의미가 완결됩니다(블로그 글, 카드 등).

```html
<!-- About 섹션은 페이지 구획이므로 section (index.html:41) -->
<section id="about" class="section reveal">
  <!-- 활발이·수줍이 소개는 각각 독립 콘텐츠이므로 article -->
  <article class="profile">...</article>  <!-- index.html:46 -->
  <article class="profile">...</article>  <!-- index.html:54 -->
</section>
```

---

### 2. `defer` 속성

**정의** — `<script>` 태그에 `defer`를 붙이면 HTML 파싱을 멈추지 않고 JS 파일을 백그라운드에서 내려받은 뒤, HTML 파싱이 완전히 끝난 후에 실행합니다.

**`defer`가 없으면 생기는 문제** — 브라우저가 `<script>`를 만나는 순간 HTML 파싱을 멈추고 JS를 실행합니다. `querySelector('.hamburger')`처럼 DOM을 찾는 코드가 실행될 때 해당 요소가 아직 파싱되지 않았으면 `null`을 반환해 오류가 납니다.

**이 프로젝트에서 사용한 위치**
```html
<!-- index.html:8 — head 안에 두면서도 DOM이 모두 준비된 뒤 실행 보장 -->
<script src="js/main.js" defer></script>
```

---

### 3. HTML / CSS / JS 파일 분리 이유

**관심사 분리(Separation of Concerns)** — 각 파일이 하나의 역할만 담당하도록 나눕니다.

| 파일 | 역할 |
|------|------|
| `index.html` | 구조 — 무엇이 있는가 |
| `css/style.css` | 표현 — 어떻게 보이는가 |
| `js/main.js` | 동작 — 어떻게 작동하는가 |

**이점**
- 스타일을 바꿀 때 HTML을 건드리지 않아도 됩니다.
- 브라우저가 각 파일을 별도로 캐시할 수 있어 재방문 시 더 빠르게 로드됩니다.
- 여러 HTML 파일이 하나의 CSS를 공유하는 확장도 쉽습니다.

---

### 4. CSS 변수(`:root`)로 관리하는 이유

**정의** — CSS 사용자 정의 속성(Custom Property). `--이름: 값` 형식으로 선언하고 `var(--이름)`으로 사용합니다. `:root`는 최상위 요소(`<html>`)를 가리키므로 여기에 선언한 변수는 페이지 전체에서 사용할 수 있습니다.

**이점**
- **일관성**: 같은 색상·간격을 여러 곳에서 쓸 때 변수 하나로 통일합니다.
- **유지보수**: 브랜드 색상을 바꿀 때 변수 하나만 수정하면 파일 전체에 즉시 반영됩니다.
- **다크 모드 구현**: `[data-theme="dark"]`에서 변수 값만 재정의하면 각 컴포넌트마다 다크 모드 스타일을 별도로 중복 작성하지 않아도 됩니다.

**이 프로젝트에서 사용한 위치**
```css
/* css/style.css:2-14 — 라이트 모드 변수 선언 */
:root {
  --color-primary: #e8203a;    /* 체리 빨강 */
  --color-bg: #fffaf0;         /* 크림색 배경 */
  --space-md: 1rem;
}

/* css/style.css:17-24 — 다크 모드에서 변수 재정의 */
[data-theme="dark"] {
  --color-primary: #ff5470;
  --color-bg: #1c1618;
}
```
JS에서 `data-theme` 속성을 바꾸면(`js/main.js:38`) CSS 변수가 자동으로 교체되어 전체 색상이 바뀝니다.

---

### 5. Flexbox와 Grid

**Flexbox**
**정의** — 한 방향(가로 또는 세로) 정렬을 제어하는 1차원 레이아웃 모델입니다. 요소를 한 줄로 늘어놓거나 줄바꿈(wrap)할 때 유용합니다.

**이 프로젝트에서 Flexbox를 쓴 곳**

| 요소 | 목적 | 코드 위치 |
|------|------|-----------|
| `.nav` | 로고(왼쪽)와 메뉴(오른쪽) 양 끝 정렬 | `css/style.css:61-66` |
| `.nav-right` | 테마 토글 버튼과 햄버거 버튼 나란히 배치 | `css/style.css:263-267` |
| `.skill-list` | Skills 태그 가로 나열 + 줄바꿈 | `css/style.css:175-179` |
| `.filter-bar` | 언어 필터 버튼 나열 + 줄바꿈 | `css/style.css:400-405` |
| `.social-list` | 푸터 소셜 링크 가운데 정렬 | `css/style.css:484-489` |

**Grid**
**정의** — 행과 열 두 방향의 격자를 동시에 제어하는 2차원 레이아웃 모델입니다. 카드처럼 여러 개를 바둑판 형태로 배치할 때 유용합니다.

**이 프로젝트에서 Grid를 쓴 곳**

| 요소 | 목적 | 코드 위치 |
|------|------|-----------|
| `.project-grid` | 저장소 카드를 화면 폭에 따라 열 개수 자동 조정 (`auto-fit`, `minmax`) | `css/style.css:196-200` |
| `.about-wrap` (768px 이상) | 활발이·수줍이 카드를 2열로 배치 | `css/style.css:229-233` |

**선택 기준**: 한 줄로 늘어놓으면 Flexbox, 바둑판처럼 배치하면 Grid를 선택했습니다.

---

### 6. 미디어 쿼리와 모바일 퍼스트

**미디어 쿼리** — `@media` 규칙으로 화면 너비 등 조건에 따라 CSS를 선택적으로 적용하는 문법입니다.

**모바일 퍼스트** — 가장 좁은 화면(모바일)을 기본 스타일로 작성하고, `min-width`로 화면이 넓어질 때만 스타일을 덧붙이는 방식입니다.

**왜 모바일 퍼스트인가**
- **성능**: 모바일 기기는 화면이 작고 네트워크 환경이 제약적입니다. 필요한 스타일만 먼저 적용하고 넓은 화면에서 추가하면 불필요한 CSS 덮어쓰기(override)가 줄어듭니다.
- **콘텐츠 우선**: 좁은 화면부터 설계하면 무엇이 핵심인지 먼저 결정하게 되어 정보 계층을 자연스럽게 정리할 수 있습니다.

**이 프로젝트에서 사용한 위치**
```css
/* 기본(모바일): 햄버거 버튼 보임, 메뉴 숨김 */
/* css/style.css:74-97 */

/* 태블릿 이상(768px): 햄버거 숨기고 메뉴 가로 표시 */
@media (min-width: 768px) { /* css/style.css:216-247 */
  .hamburger { display: none; }
  .nav-menu { display: flex; position: static; }
}

/* 데스크톱(1024px): 콘텐츠 최대 폭 1000px 제한 */
@media (min-width: 1024px) { /* css/style.css:250-260 */ }
```

---

### 7. `onclick` 인라인 속성 대신 `addEventListener`를 쓰는 이유

**`addEventListener(이벤트, 함수)`** — 특정 이벤트가 발생했을 때 실행할 함수를 등록합니다.

**비교**

| 항목 | `onclick` 인라인 | `addEventListener` |
|------|------------------|--------------------|
| 위치 | HTML 태그 안 | JS 파일 |
| 관심사 분리 | HTML과 JS 섞임 | HTML(구조)과 JS(동작) 분리 |
| 다중 등록 | 하나만 가능 (덮어씀) | 여러 개 가능 |
| 이벤트 위임 | 불가 | 가능 |

**이 프로젝트에서 사용한 위치**
```javascript
hamburger.addEventListener('click', () => { ... });     // js/main.js:12
document.addEventListener('keydown', (event) => { ... }); // js/main.js:24
window.addEventListener('scroll', () => { ... });       // js/main.js:76
form.addEventListener('submit', async (event) => { ... }); // js/main.js:300
```
이 프로젝트 전체에 `onclick` 인라인 속성은 하나도 없습니다.

---

### 8. 이벤트 위임 (Event Delegation)

**정의** — 각 자식 요소에 이벤트를 하나씩 등록하는 대신, 공통 부모 요소 하나에 이벤트를 등록해 자식 이벤트를 한꺼번에 처리하는 패턴입니다. 이벤트가 자식에서 부모로 전파(버블링)되는 성질을 활용합니다.

**왜 사용하는가** — JS로 동적으로 생성된 요소는 생성 전에 이벤트를 등록할 수 없습니다. 카드가 100개여도 이벤트 리스너는 부모에 하나만 등록하면 됩니다.

**`event.target.closest(선택자)`** — 클릭된 요소부터 조상으로 올라가며 선택자와 일치하는 가장 가까운 요소를 반환합니다. 버튼 내부 아이콘을 클릭해도 버튼을 정확히 찾을 수 있습니다.

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:222-239
// 필터·더보기·재시도 버튼이 render()로 동적 생성되므로 부모에 위임
projectContainer.addEventListener('click', (event) => {
  if (event.target.closest('.retry-btn')) { loadRepos(); return; }
  if (event.target.closest('.more-btn')) { ... return; }
  const filterBtn = event.target.closest('.filter-btn');
  if (filterBtn) { ... }
});

// js/main.js:17-20 — 메뉴 링크 클릭 위임
navMenu.addEventListener('click', (event) => {
  if (event.target.closest('a')) { setMenu(false); }
});
```

---

### 9. 화살표 함수 / 구조분해 할당 / 템플릿 리터럴

**화살표 함수 (Arrow Function)**
**정의** — `function` 키워드 없이 `() => {}` 형식으로 함수를 작성하는 ES6 문법입니다.

```javascript
// js/main.js:6
const setMenu = (isOpen) => {
  navMenu.classList.toggle('active', isOpen);
};

// js/main.js:113 — 한 줄로 반환
const escapeHTML = (text) => String(text ?? '').replace(/&/g, '&amp;')...;
```

**구조분해 할당 (Destructuring Assignment)**
**정의** — 객체나 배열에서 필요한 값을 한 번에 꺼내 변수에 담는 ES6 문법입니다.

```javascript
// js/main.js:122 — API 응답 객체에서 필요한 필드만 추출
const { name, description, language, stargazers_count, html_url } = repo;

// js/main.js:77 — window에서 scrollY만 추출
const { scrollY } = window;

// js/main.js:137 — state 객체 분해
const { status, repos, filter, showAll } = state;
```

**템플릿 리터럴 (Template Literal)**
**정의** — 백틱(`` ` ``)으로 감싸고 `${표현식}`으로 값을 삽입하는 ES6 문자열 문법입니다. 여러 줄 문자열도 그대로 작성할 수 있습니다.

```javascript
// js/main.js:103 — URL 조립
const API_URL = `https://api.github.com/users/${GITHUB_ID}/repos?sort=updated&per_page=100`;

// js/main.js:123-132 — 여러 줄 HTML 문자열 생성
return `
  <article class="project-card">
    <h3>${escapeHTML(name)}</h3>
    <p>${escapeHTML(description || '설명이 없습니다.')}</p>
  </article>
`;
```

---

### 10. 배열 메서드 (`map`, `filter`, `slice`, `Set`)

**정의**
- **`map(fn)`** — 각 요소를 함수에 통과시켜 새 배열을 만듭니다. 원본 배열은 바뀌지 않습니다.
- **`filter(fn)`** — 함수가 `true`를 반환하는 요소만 모아 새 배열을 만듭니다.
- **`slice(start, end)`** — 배열의 일부를 잘라 새 배열로 반환합니다. 원본 배열은 바뀌지 않습니다.
- **`Set`** — 중복을 허용하지 않는 자료구조입니다. 배열을 `Set`에 넣으면 중복이 자동 제거됩니다.

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:158-161 — 중복 없는 언어 목록 추출 (4단계)
const languages = [
  'All',
  ...new Set(
    repos.map((repo) => repo.language)  // 1. 각 저장소에서 언어만 추출
         .filter(Boolean)               // 2. null/undefined 제거
  )                                     // 3. Set으로 중복 제거
  // 4. 스프레드로 배열 변환 → ['All', 'JavaScript', 'CSS', ...]
];

// js/main.js:164-165 — 선택 언어로 필터링
const filteredRepos = filter === 'All'
  ? repos
  : repos.filter((repo) => repo.language === filter);

// js/main.js:168-170 — 처음 4개만 표시
const visibleRepos = showAll
  ? filteredRepos
  : filteredRepos.slice(0, INITIAL_COUNT);

// js/main.js:174-180 — 필터 버튼 HTML 생성
const filterButtons = languages.map((lang) => `<button ...>${lang}</button>`).join('');

// js/main.js:195 — 카드 HTML 생성
${visibleRepos.map(createCard).join('')}
```

---

### 11. `async/await`와 `try/catch`

**정의**
- **`async` 함수** — 항상 Promise를 반환하는 함수입니다. 함수 안에서 `await`를 사용할 수 있습니다.
- **`await`** — Promise가 완료될 때까지 함수 실행을 잠시 멈추고 결과값을 받습니다. 콜백이나 `.then()` 없이 비동기 코드를 동기 코드처럼 읽기 쉽게 작성할 수 있습니다.
- **`try/catch`** — `try` 블록 안에서 오류가 발생하면 `catch` 블록이 실행됩니다.
- **`fetch` API** — 브라우저 내장 함수로 HTTP 요청을 보냅니다. Promise를 반환합니다.

**주의사항** — `fetch`는 404나 403 응답을 오류로 처리하지 않고 정상 응답으로 간주합니다. `response.ok`(`status` 200~299)를 직접 확인해 에러를 발생시켜야 합니다.

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:202-218 — GitHub API 호출
const loadRepos = async () => {
  try {
    const response = await fetch(API_URL);         // 요청 보내기
    if (!response.ok) {
      throw new Error(`요청 실패: ${response.status}`); // 403·404 등 직접 에러 발생
    }
    const repos = await response.json();           // JSON 파싱
    state = { status: 'success', repos, ... };
  } catch (error) {
    state = { status: 'error', ... };              // 네트워크 오류 또는 위의 throw 처리
  }
};

// js/main.js:288-298 — 폼 전송
const sendForm = async () => {
  const response = await fetch(FORM_ENDPOINT, { method: 'POST', ... });
  if (!response.ok) throw new Error(`전송 실패: ${response.status}`);
};
```

---

### 12. 이벤트 → 상태 변경 → 화면 업데이트

**정의** — UI를 "현재 상태를 보고 화면을 그리는 함수(`render`)"로 구성하면, 이벤트가 발생했을 때 상태만 바꾸고 `render()`를 호출하면 됩니다. 화면을 직접 조작하는 코드가 `render()` 한 곳에 모여 버그를 추적하기 쉽습니다. 이후 React에서 배울 "state가 바뀌면 화면이 다시 렌더링된다"는 개념의 기초입니다.

**이 프로젝트에서 사용한 흐름**

| 이벤트 | 상태 변경 | 화면 업데이트 | 코드 위치 |
|--------|-----------|---------------|-----------|
| 필터 버튼 클릭 | `state.filter` 변경 | `render()` → 카드 목록 교체 | `js/main.js:234-237` |
| 더보기 버튼 클릭 | `state.showAll` 토글 | `render()` → 표시 카드 수 변경 | `js/main.js:228-231` |
| 다시 시도 클릭 | `state.status = 'loading'` | `render()` → 스피너 표시 | `js/main.js:223-226` |
| 테마 토글 클릭 | `data-theme` 속성 변경 | CSS 변수 교체로 전체 색상 자동 변경 | `js/main.js:56-59` |
| 폼 제출 | `submitBtn.disabled = true` | 버튼 비활성화 → 성공/실패 메시지 | `js/main.js:312-327` |

```javascript
// js/main.js:110 — 단일 state 객체 (단일 진실 공급원)
let state = { status: 'loading', repos: [], filter: 'All', showAll: false };

// js/main.js:136-199 — render(): 상태를 보고 화면을 결정
const render = () => {
  const { status, repos, filter, showAll } = state;
  if (status === 'loading') { /* 스피너 */ }
  else if (status === 'error') { /* 에러 + 재시도 버튼 */ }
  else if (repos.length === 0) { /* 빈 상태 */ }
  else { /* 카드 목록 + 필터 + 더보기 */ }
};
```

---

### 13. `state` 객체를 따로 만들어서 관리한 이유

낱개 변수(`let status`, `let repos`, `let filter`, `let showAll`)로 흩어 놓아도 동작은 하지만 두 가지 문제가 생깁니다.

1. **추적 어려움** — 어떤 변수가 화면에 영향을 주는지 파악하기 어렵습니다.
2. **상태 불일치 버그** — 예: `status`는 `error`로 바뀌었는데 이전 `repos`나 `showAll`이 그대로 남아 렌더링이 엉키는 경우.

하나의 `state` 객체로 묶으면 이 객체 하나가 화면의 **단일 진실 공급원(Single Source of Truth)** 이 됩니다. 연관된 상태를 한 번에 일관되게 갱신하고 단일 `render()`로 화면을 동기화할 수 있습니다.

```javascript
// js/main.js:229 — 연관 상태를 스프레드로 한 번에 갱신
state = { ...state, showAll: !state.showAll };

// js/main.js:236 — 필터 변경 시 showAll도 함께 초기화
state = { ...state, filter: filterBtn.dataset.lang, showAll: false };

// js/main.js:203 — 재시도 시 모든 상태를 초기값으로 한 번에 리셋
state = { status: 'loading', repos: [], filter: 'All', showAll: false };
```

---

### 14. `IntersectionObserver`

**정의** — 특정 요소가 뷰포트(화면에 보이는 영역)에 얼마나 들어왔는지 비동기로 감지하는 브라우저 내장 API입니다. `scroll` 이벤트를 직접 사용하는 것보다 성능이 좋습니다.(`scroll` 이벤트는 스크롤마다 계속 실행되지만 `IntersectionObserver`는 가시성이 변할 때만 실행됩니다.)

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:88-99
const REVEAL_THRESHOLD = 0.2; // 요소가 20% 보이면 등장

const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible'); // visible 클래스 추가
      observer.unobserve(entry.target);      // 한 번 등장하면 감시 종료
    }
  });
}, { threshold: REVEAL_THRESHOLD });

document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
```

CSS와의 연결:
```css
/* css/style.css:334-343 */
.reveal { opacity: 0; transform: translateY(30px); transition: opacity 0.6s, transform 0.6s; }
.reveal.visible { opacity: 1; transform: translateY(0); }
```

---

### 15. `localStorage`

**정의** — 브라우저에 데이터를 키-값 쌍으로 저장하는 웹 저장소입니다. 페이지를 닫거나 새로고침해도 데이터가 유지됩니다.(`sessionStorage`는 탭을 닫으면 사라지지만 `localStorage`는 직접 삭제하기 전까지 남습니다.)

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:48-50 — 저장된 테마 불러오기 (없으면 null 반환)
const saved = localStorage.getItem('theme');

// js/main.js:58-59 — 사용자가 직접 선택한 테마 저장
localStorage.setItem('theme', next);

// js/main.js:63-66 — 직접 선택한 적 없으면 시스템 설정을 따름
if (!localStorage.getItem('theme')) {
  applyTheme(event.matches ? 'dark' : 'light');
}
```

---

### 16. XSS 방지와 `escapeHTML`

**XSS(Cross-Site Scripting)** — 외부에서 받은 데이터에 `<script>` 같은 HTML 태그가 들어 있을 때, 그대로 `innerHTML`에 삽입하면 악성 코드가 실행되는 보안 취약점입니다.

**방어 방법** — `<`, `>`, `&`, `"` 같은 특수문자를 HTML 엔티티(`&lt;`, `&gt;`, `&amp;`, `&quot;`)로 바꿔 태그로 해석되지 않게 합니다.

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:113-118
const escapeHTML = (text) =>
  String(text ?? '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')    // <script> → &lt;script&gt; (태그로 해석 안 됨)
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');

// js/main.js:125,126,128,130 — API에서 받은 모든 문자열을 escapeHTML로 감싸서 삽입
<h3>${escapeHTML(name)}</h3>
<p>${escapeHTML(description || '설명이 없습니다.')}</p>
```

---

### 17. `aria-*` 접근성 속성

**ARIA(Accessible Rich Internet Applications)** — 스크린리더 등 보조 기기가 동적인 UI 상태를 파악할 수 있도록 HTML에 추가 정보를 제공하는 속성들입니다.

**이 프로젝트에서 사용한 위치**

| 속성 | 역할 | 코드 위치 |
|------|------|-----------|
| `aria-label` | 아이콘 버튼의 의미를 텍스트로 제공 | `index.html:22-23` |
| `aria-expanded` | 햄버거 버튼이 메뉴를 열었는지 닫았는지 표시 | `index.html:23`, `js/main.js:8` |
| `aria-controls` | 이 버튼이 어느 요소를 제어하는지 연결 | `index.html:23` |
| `aria-describedby` | 입력칸이 어느 에러 메시지와 연결되는지 지정 | `index.html:85,91,97` |
| `aria-invalid` | 입력값이 유효하지 않을 때 오류 상태 표시 | `index.html:85`, `js/main.js:267` |
| `aria-live="polite"` | 에러 메시지가 동적으로 바뀔 때 스크린리더가 즉시 읽도록 설정 | `index.html:86,92,98,104,105` |

---

### 18. `prefers-color-scheme` / `prefers-reduced-motion`

**정의** — 사용자의 운영체제 설정을 CSS·JS에서 감지하는 미디어 쿼리입니다.

- **`prefers-color-scheme: dark`** — 운영체제를 다크 모드로 설정했을 때 적용됩니다.
- **`prefers-reduced-motion: reduce`** — "동작 줄이기"를 켰을 때 적용됩니다. 전정 장애 등이 있는 사용자는 과도한 애니메이션에 불편함을 느낄 수 있습니다.

**이 프로젝트에서 사용한 위치**
```javascript
// js/main.js:34 — 시스템 다크 모드 감지
const systemDarkQuery = window.matchMedia('(prefers-color-scheme: dark)');

// js/main.js:333,352-354 — 동작 줄이기 감지 → 타이핑 효과 미적용
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
if (typingEl && !reduceMotion.matches) {
  typeText(typingEl, typingEl.textContent.trim(), TYPING_SPEED);
}
```
```css
/* css/style.css:567-577 — 동작 줄이기 → 스크롤 애니메이션·부드러운 스크롤 비활성화 */
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  .reveal { opacity: 1; transform: none; transition: none; }
}
```

## 참고 사항

- 문의 폼에 입력한 이름, 이메일, 메시지는 전달을 위해 외부 서비스(Formspree)를 거쳐 전송됩니다. 테스트에는 가짜 값을 사용했습니다.
- GitHub API는 인증 없이 **시간당 60회**까지 호출할 수 있습니다. 제한을 넘기면(403 응답) 에러 상태 UI가 표시됩니다. 짧은 시간에 새로고침을 반복하지 마세요.
- 최신 Chrome 브라우저 기준으로 확인했습니다.
- 캐릭터 이미지(활발이, 수줍이)는 직접 준비한 가상의 캐릭터입니다.
