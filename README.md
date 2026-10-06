# Eulji Bridge — Web

을지브릿지 사용자 웹 · 관리자 백오피스 (반응형)

## 범위
- 사용자 화면 **44종** (모바일 브라우저 대응 반응형)
- 백오피스 **8종** (관리자)

## 기술 스택
- **React · Next.js 14 (App Router)** + TypeScript
- Tailwind CSS
- TanStack Query (서버 상태) · Zustand (인증·전역 UI) · React Hook Form + Zod

## 문서
기획·운영 문서는 [`EuljiBridge/PM`](https://github.com/EuljiBridge/PM) 레포에 있다.
- [05. 프론트엔드 기능 명세](https://github.com/EuljiBridge/PM/blob/main/docs/pm/05_기능명세_프론트엔드.md) — 사용자 화면 44종 + 백오피스 8종
- [06. 디자인 명세](https://github.com/EuljiBridge/PM/blob/main/docs/pm/06_기능명세_디자인.md)
- [08. API 계약](https://github.com/EuljiBridge/PM/blob/main/docs/pm/08_API_계약.md) — FE ↔ BE 인터페이스

## 브랜치 전략
`main`(배포) ← `develop`(통합) ← `feature/{기능ID}-{요약}`

## 시작하기

개발환경은 **황유찬(FE 팀장)이 초기 세팅**하고, 팀원은 레포를 clone해서 작업한다. 환경 설정 변경은 팀장이 PR로 반영한다.

```bash
git clone https://github.com/EuljiBridge/eulji-bridge-web.git
cd eulji-bridge-web
```

이후 실행 명령은 초기 세팅 PR에서 이 README에 확정한다.
