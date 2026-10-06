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
```bash
# TODO: S1 스프린트에 Next.js 프로젝트 스캐폴딩 (황유찬)
```
