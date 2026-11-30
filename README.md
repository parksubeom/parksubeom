# 프론트엔드 엔지니어 박수범

비즈니스 문제를 기술로 풀고 포용적인 인터페이스로 누구도 소외되지 않는 웹을 만듭니다. 문제를 정의하고 가설을 검증하고 운영하는 과정 전체를 보며 구현한 기능이 실제 성과로 이어지게 하는 데 집중합니다.

<a href="https://subeomdev.vercel.app/blog"><img src="https://img.shields.io/badge/Tech_Log-20C20E?style=for-the-badge&logo=tistory&logoColor=white" alt="Blog"/></a>
<a href="https://subeomdev.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-443E38?style=for-the-badge&logo=react&logoColor=white" alt="Portfolio"/></a>

---

## Awards

- **2026 데이터+AI 혁신 챌린지: 데이터안심구역 경진대회 — 최우수상 (한국국토정보공사장상)**  
  <sub>과학기술정보통신부 주최 · 한국데이터산업진흥원 주관 · 일반 부문 · 1인 참가(팀 서울평평단)</sub>

---

## Featured Projects

### Claude Skills Panel — VSCode / Cursor 확장 프로그램

Open VSX Registry에 게시한 오픈소스 익스텐션입니다. VSCode, Cursor, VSCodium 등 Open VSX 호환 IDE에서 사용할 수 있습니다.

<p align="center">
  <a href="https://open-vsx.org/extension/parksubeom/claude-skills-panel">
    <img src="https://img.shields.io/open-vsx/v/parksubeom/claude-skills-panel?style=for-the-badge&label=Open%20VSX&color=c160ef&logo=eclipseide&logoColor=white" alt="Open VSX Version"/>
  </a>
  <a href="https://open-vsx.org/extension/parksubeom/claude-skills-panel">
    <img src="https://img.shields.io/open-vsx/dt/parksubeom/claude-skills-panel?style=for-the-badge&label=Downloads&color=20C20E" alt="Downloads"/>
  </a>
  <a href="https://open-vsx.org/extension/parksubeom/claude-skills-panel">
    <img src="https://img.shields.io/badge/Install-Open%20VSX에서%20설치-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install"/>
  </a>
</p>

> **▶ [Open VSX에서 바로 설치하기](https://open-vsx.org/extension/parksubeom/claude-skills-panel)** &nbsp;·&nbsp; Publisher: `parksubeom.claude-skills-panel`

<details>
<summary><b>Claude Skills를 폴더 안 뒤지고 GUI에서 켜고 끄기 — Open VSX 배포</b></summary>

<br/>

**배경 · 문제**
- Claude Skills(SKILL.md 기반 작업별 지침 모음)는 유용하지만 지금 어떤 스킬이 켜져 있는지 보려면 매번 `~/.claude/skills` 폴더를 직접 열어 확인해야 했다. 한눈에 보고 스위치처럼 켜고 끌 도구가 없어 직접 만들었다.

**접근**
- 워크스페이스·전역 스킬을 사이드 패널에 목록(Tree View)으로 보여주고 파일을 직접 고치지 않아도 클릭 한 번으로 켜고 끄게 했다.
- 목록에 마우스를 올리면 스킬 설명(frontmatter의 name/description)이 바로 보이고 파일이 추가·삭제되면 화면에 실시간으로 반영된다.
- 파일 변경 감지는 처음엔 기본 기능(`fs.watch`)으로 했는데 리눅스에서 하위 폴더를 못 잡고 저장을 놓쳤다. 그래서 더 안정적인 라이브러리(chokidar)로 바꾸고 짧은 시간에 몰려 오는 변경은 하나로 묶었다(150ms 디바운스).
- 스킬 상태는 '프로젝트별'과 '전역'으로 나눠 저장해 한 프로젝트 설정이 다른 프로젝트로 새지 않게 했다.
- 켜기/끄기는 각각 별도 명령으로 나눠서 빠르게 연타해도 상태가 꼬이지 않는다.
- 남이 만든 SKILL.md 내용은 신뢰하지 않도록 설정(`isTrusted = false`)해 의도치 않은 명령 실행을 막았다.

**결과**
- 실제로 불편했던 문제를 푸는 도구를 직접 만들어 확장 마켓(Open VSX)에 publisher(`parksubeom.claude-skills-panel`)로 정식 배포했다.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/1664892d-942e-4c51-80d8-93fc7d471c95" alt="스킬 토글 동작"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/9cc877b4-097e-4eda-a001-b4af14620b70" alt="frontmatter tooltip 표시"/>
    </td>
  </tr>
</table>

</details>

---

### claude-distill — Claude Code 세션 지식 자동 축적 CLI

Hook 기반 피드백 루프입니다. Claude Code 세션이 끝날 때마다 트랜스크립트를 분석해 배운 것(`knowledge.md`)과 실수·함정(`gotchas.md`)을 자동으로 누적합니다. "매일 새로 출근하는 알바생" 같던 AI가 다음 세션에는 지난 세션의 교훈을 알고 시작하니 같은 설명을 반복할 필요가 없습니다.

<p align="center">
  <a href="https://www.npmjs.com/package/claude-distill">
    <img src="https://img.shields.io/npm/v/claude-distill?style=for-the-badge&label=npm&color=c160ef&logo=npm&logoColor=white" alt="npm Version"/>
  </a>
  <a href="https://www.npmjs.com/package/claude-distill">
    <img src="https://img.shields.io/npm/dt/claude-distill?style=for-the-badge&label=Downloads&color=20C20E&logo=npm&logoColor=white" alt="npm Downloads"/>
  </a>
  <a href="https://github.com/parksubeom/claude-distill">
    <img src="https://img.shields.io/badge/Repo-claude--distill-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"/>
  </a>
</p>

> **▶ [npm에서 보기](https://www.npmjs.com/package/claude-distill)** &nbsp;·&nbsp; 설치: `npm install -g claude-distill && claude-distill init`

<details>
<summary><b>AI가 지난 세션 교훈을 기억하게 — 대부분 무료로 동작</b></summary>

<br/>

**배경 · 문제**
- Claude Code는 대화 세션이 바뀌면 지난번에 배운 것·실수·의사결정을 기억하지 못해 매번 같은 맥락을 다시 설명해야 했다("매일 새로 출근하는 알바생" 같은 문제).

**접근**
- 세션이 끝나면 대화를 자동으로 분석해 '배운 것'(`knowledge.md`)과 '실수·함정'(`gotchas.md`)을 파일로 쌓고 11가지 종류로 분류했다.
- 대화의 한글 비율을 보고 한국어/영어를 자동으로 골라 기록하게 했다. 결과는 그냥 텍스트(markdown)라 직접 고치거나 지울 수 있다(지운 항목은 다음 세션에 다시 안 나옴).
- 비용을 줄이려 여러 단계로 걸렀다. 공짜 규칙으로 먼저 거른 뒤 값싼 모델에 "기록할 가치가 있나?"만 한 번 묻고 마지막에 중복을 제거한다. 그 결과 세션의 약 90%가 비싼 분석 전에 걸러져 비싼 호출이 약 1/10로 줄었다.
- 개인정보 보호를 위해 중간 서버 없이 내 컴퓨터에서 바로 API로 보내고 대화 원문은 저장하지 않았다(중복 확인용 짧은 해시만 저장).
- 다른 라이브러리 없이 50KB로 만들어 코드를 통째로 확인할 수 있다. 설정만 지우면 언제든 끌 수 있다.

**결과**
- 대부분 세션은 거의 0원, 실제 분석까지 간 세션만 약 0.1달러 수준으로 비용을 눌렀다. npm에 배포.

</details>

---

### bumpist-code — 프론트엔드 표준 배포 CLI (Claude Code 스킬 허브)

오픈소스 CLI입니다. Vue · React · Next.js 프론트엔드 공통 규칙과 Claude Code 스킬을 `npx` 한 줄로 프로젝트에 배선합니다. npm에 semver로 배포해 표준으로 삼아 매번 같은 품질로 작업합니다.

<p align="center">
  <a href="https://www.npmjs.com/package/bumpist-code">
    <img src="https://img.shields.io/npm/v/bumpist-code?style=for-the-badge&label=npm&color=6d6afe&logo=npm&logoColor=white" alt="npm Version"/>
  </a>
  <a href="https://www.npmjs.com/package/bumpist-code">
    <img src="https://img.shields.io/npm/dt/bumpist-code?style=for-the-badge&label=Downloads&color=20C20E&logo=npm&logoColor=white" alt="npm Downloads"/>
  </a>
  <a href="https://github.com/parksubeom/bumpist-fe-guide">
    <img src="https://img.shields.io/badge/Repo-bumpist--fe--guide-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repository"/>
  </a>
</p>

> **▶ [npm에서 보기](https://www.npmjs.com/package/bumpist-code)** &nbsp;·&nbsp; 설치: `npx bumpist-code@latest init`

<details>
<summary><b>프론트엔드 작업 규칙을 명령어 한 줄로 새 프로젝트에 세팅</b></summary>

<br/>

**배경 · 문제**
- 프로젝트마다 폴더 구조·컴포넌트 작성법·테스트·커밋 방식이 제각각이었고 AI 코딩 도구에도 매번 같은 규칙을 다시 알려줘야 했다. 그래서 작업 규칙과 그 규칙대로 일해 주는 Claude Code 스킬을 한 묶음으로 만들어 명령어 한 줄로 어떤 프로젝트에나 깔리게 했다.

**접근**
- `npx bumpist-code init` 한 줄이면 규칙·스킬·문서가 프로젝트 `.claude/`에 복사되고 `CLAUDE.md`까지 자동 연결된다.
- `package.json`을 보고 어떤 프레임워크(Vue/React/Next.js)인지 자동으로 알아내 맞는 규칙을 고른다.
- 작업 종류에 맞는 14개 스킬(계획 세우기·기능 추가·API 타입 생성·테스트 작성·PR 준비 등)을 제공한다.
- 접근성 기준(WCAG AA)과 폴더 구조 설계 방식(Feature-Sliced Design)을 기본으로 넣었다.
- '복사해서 넣는' 방식이라 원본과 계속 연결되지 않고 받은 시점의 버전이 그대로 고정된다.
- 버전 규칙(semver)으로 배포해 프로젝트마다 다른 버전을 따로 쓸 수 있고 어떤 버전을 받았는지도 기록해 둔다.

**결과**
- npm에 배포했고 실제 서비스 MVP([re-pin](https://github.com/parksubeom/re-pin))을 이걸로 시작해 Next.js 트랙까지 검증했다.

</details>

---

### MathCanvas — 웹 수학 수업 저작·발표 도구 (프론트엔드)

초·중등 수학 수업용 웹 도구입니다. 교사가 3D 입체·저울·수직선 같은 교구로 캔버스를 꾸미고 슬라이드로 엮어 발표하면 학생 화면에 실시간으로 미러링됩니다. 학생이 푼 과정은 기록돼 교사가 다시 재생해 볼 수 있습니다. 2026년 9월에 서비스를 열었습니다.

`회사 프로젝트 · Frontend · 2026.03–` &nbsp;·&nbsp; `Vue 3 · TypeScript · Pinia · Three.js(WebGL) · Vitest · Playwright`

| 개선한 것 | 전 → 후 | 방법 |
|---|---|---|
| 캔버스 저장 (3D 교구 9개) | 10.1초 → 0.56초 | 학생 활동 쪽에 있던 화면 캡처 구현을 공용화해 교체 |
| 슬라이드 전환 | 2.8초 → 0.3초 | 떠나는 슬라이드의 썸네일 캡처를 전환과 분리하고 편집했을 때만 캡처 |
| 학생 풀이 기록 (3D, 조작 20번) | 3,755KB → 9.3KB | 바뀐 것만 저장(델타) + 다시 만들 수 있는 3D 데이터 제외 + gzip |
| 3D 교구 조작 | 13 → 51fps | 화면이 바뀔 때만 다시 그리기 |
| 발표 중 WebGL 컨텍스트 | 18개 → 2개 | 교구끼리 렌더러 공유 (브라우저 한도 16개를 넘으면 학생 화면이 꺼졌음) |
| 지우개 이동 1회 | 15.67ms → 0.03ms | 프레임 예산으로 우선순위를 다시 매기고 경계상자로 먼저 거르기 |

수치는 모두 브라우저에서 직접 잰 값입니다.

<details>
<summary><b>구조 작업과 일하는 방식</b></summary>

<br/>

**구조**
- **렌더링 경로 통합** — 슬라이드 속 캔버스만 별도 번들(shadow DOM 임베드)로 돌아 편집기·뷰어·발표 화면의 동작이 어긋났다. 임베드를 걷어내고 앱 컴포넌트 직접 렌더 한 경로로 합쳤다(번들 진입점 417줄 등 삭제). 전환 중 나온 「배선 하나가 빠지면 조용히 무동작」 회귀 6건은 배선 목록을 테스트로 고정했다.
- **풀이 재생 엔진** — 학생 조작 기록을 타임스탬프에 비례해 배속(0.5~2배)으로 재생한다. 3D 교구는 카메라 상태를 보간해 궤적을 살렸다.
- **발표 미러 지연** — 카메라 메시지마다 다시 그리느라 큐가 쌓여 학생 화면이 0.3~0.5초 밀렸다. 프레임마다 최신 값 하나만 반영하도록 바꿨다.
- **전개도 슬라이더 멈춤** — 매 프레임 반응형 스토어에 쓰던 값을 원본 객체(toRaw)로 바꿔 100ms 넘는 멈춤을 38초 동안 16회 → 1회로 줄였다.

**일하는 방식**
- 원격 화면처럼 체감이 왜곡되는 환경에서도 처리 시간·프레임 주기를 코드로 재고, 고친 것을 켜고 끄며 비교한다.
- 고칠 때마다 재발 방지 테스트를 함께 남긴다. Vitest 테스트 5,000개 이상을 상시 돌리고, 고친 코드를 되돌려 테스트가 실제로 실패하는지 확인한다.
- 선택지와 위험도를 기획자·PM이 읽기 쉬운 말로 먼저 정리해 결정 라운드를 줄인다.
- 가설이 측정으로 틀리면 그 가설로 만든 수정·테스트를 함께 되돌린다.

</details>

---

## Work Experience

### (주)코드넛 | Frontend Developer (2026.03 - Present)
- 웹 수학 수업 도구 MathCanvas 프론트엔드 개발, 2026년 9월 서비스 오픈 (자세한 성과는 위 Featured Projects)
- 캔버스 저장 10.1초 → 0.56초, 슬라이드 전환 2.8초 → 0.3초, 학생 풀이 기록 3,755KB → 9.3KB
- Vitest 테스트 5,000개 이상으로 회귀 상시 차단, Figma 시안을 Tailwind 토큰으로 매핑

### (주)에스앤씨랩 | Consultant & Developer (2024.07 - 2026.02)
- 웹 접근성 품질 인증(WA) 심사 대응, 저축은행중앙회·신협 등 대규모 프로젝트 1차 통과율 95%
- 소통 언어를 표준화한 가이드라인 배포로 평균 재진단 횟수 2.5회 → 0~1회
- WCAG 2.2/3.0 명세 분석과 비개발 직군 대상 교육으로 질의 메일 40% 감소

### 널리소프트(SSEM) | Frontend Developer (2024.03 - 2024.07)
- SVN API 기반 배포 관제 대시보드로 배포 준비 시간 3일 단축, 휴먼 에러 100% 차단
- jQuery 레거시를 React로 옮기며 중복 코드 제거(코드 라인 27% 절감)
- 360px~2580px 반응형 리뉴얼, 공통 컴포넌트 10개 이상 설계

---

## Tech Stack

**Frameworks & Languages**

![TypeScript](https://img.shields.io/badge/typescript-%233178C6.svg?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23F7DF1E.svg?style=flat-square&logo=javascript&logoColor=black) ![React](https://img.shields.io/badge/react-%2361DAFB.svg?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-black?style=flat-square&logo=next.js&logoColor=white) ![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=flat-square&logo=vuedotjs&logoColor=%234FC08D)

**State & Data**

![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) ![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=pinia&logoColor=black) ![TanStack Query](https://img.shields.io/badge/-Tanstack%20Query-FF4154?style=flat-square&logo=react-query&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

**Styling**

![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=flat-square&logo=tailwind-css&logoColor=white)

**Quality & Tools**

![Web Accessibility](https://img.shields.io/badge/Web_Accessibility-A11Y-blue?style=flat-square) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=flat-square&logo=figma&logoColor=white)
