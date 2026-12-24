# ⏱ devTime

**개발 공부 시간을 기록하고, 꾸준함을 눈으로 확인하는 타이머**

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-5-433E38?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

2025.10 ~ 2026.01 · 1인 프론트엔드 개발

**[배포 링크](https://dev-time-one.vercel.app)**

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| **타이머** | 공부 시작·일시정지·다시 시작·종료. 새로고침해도 기록이 이어집니다 |
| **할 일 목록** | 공부를 시작할 때 할 일을 정하고, 진행하며 수정·완료합니다 |
| **학습 회고** | 공부를 마칠 때 그날의 회고를 남깁니다 |
| **대시보드** | 날짜별 공부 시간 히트맵과 통계, 지난 기록을 봅니다 |
| **랭킹** | 공부 시간 랭킹을 무한 스크롤로 봅니다 |
| **프로필** | 프로필 이미지와 기술 스택을 등록하고 수정합니다 |

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| UI | React 19, TypeScript, Vite 7, React Compiler |
| 스타일 | Tailwind CSS 4, shadcn/ui, Figma 디자인 토큰 |
| 서버 상태 | TanStack Query 5 |
| 클라이언트 상태 | Zustand 5 |
| 폼·검증 | React Hook Form, Zod |
| 라우팅 | React Router 7, Protected Route |
| 코드 품질 | ESLint, Prettier, Husky, lint-staged |

## 구현 포인트

### 1. 토큰 재발급 요청을 한 번만 보내기

여러 요청이 동시에 401을 받으면 재발급 요청도 그 수만큼 나갑니다.
진행 중인 재발급 Promise를 공유해 실제 요청은 한 번만 보내고, 나머지 요청은 그 결과를 기다렸다가 다시 보내도록 했습니다.
재발급마저 실패하면 인증·타이머·모달 상태를 함께 초기화해 화면이 어긋나지 않게 했습니다.

```ts
let refreshPromise: Promise<void> | null = null;

async function refreshAccessToken() {
  if (!refreshPromise) {
    refreshPromise = rawAxios
      .post('/api/auth/refresh', { refreshToken })
      .then((res) => setAccessToken(res.data.accessToken))
      .finally(() => (refreshPromise = null));
  }
  return refreshPromise;
}
```

### 2. 자정을 넘긴 공부 시간을 날짜별로 나누기

밤 11시에 시작해 새벽 1시에 멈추면 2시간이 시작한 날에 모두 쌓입니다.
일시정지할 때 공부 구간을 날짜 경계에서 잘라 저장해, 대시보드 히트맵이 실제 날짜와 맞도록 했습니다.

```ts
while (current < end) {
  const segmentEnd = Math.min(endOfDay(current).getTime(), end);
  // 날짜별로 공부 시간을 누적
  current = segmentEnd;
}
```

### 3. 서버 상태를 TanStack Query로 옮기기

타이머, 할 일 목록, 대시보드, 랭킹, 프로필 수정의 서버 요청을 TanStack Query로 옮겼습니다.

## 폴더 구조

Feature-Sliced Design 방식으로 나눴습니다.

```text
devTime/src
├── app        # 라우터, Protected Route
├── pages      # 홈, 대시보드, 랭킹, 마이페이지, 로그인, 회원가입
├── widgets    # 대시보드 히트맵·통계
├── features   # auth, signup, profile, timer
└── shared     # axios 인스턴스, Query Client, Zustand 스토어, 공통 UI
```

## 실행 방법

```bash
git clone https://github.com/kmj0973/devTime.git
cd devTime/devTime
npm install
# .env 파일에 VITE_API_BASE_URL을 넣어 주세요
npm run dev
```
