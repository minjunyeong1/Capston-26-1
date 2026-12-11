# 아바타 학습 서비스

카메라로 학습자의 얼굴 특징점을 읽고, 추정한 집중 상태에 맞춰 아바타 영상을 바꾸는 웹 서비스입니다. 2026학년도 1학기 캡스톤 팀 프로젝트로 개발했습니다.

## 학습 화면은 어떻게 동작하나요?

학습을 시작하면 카메라로 개인별 기준을 설정합니다. 학습 중에는 여러 프레임에서 관찰한 얼굴 특징점을 종합해 집중 상태를 추정하고, 그 결과에 따라 화면 속 아바타 영상을 전환합니다.

## 민준영의 기여

상태 전환에 맞춰 아바타 영상을 재생하는 로직을 수정하고, 화면 속 화면(PiP) 모드에서 발생한 오류를 수정했습니다. [영상 재생 로직 변경](https://github.com/minjunyeong1/Capston-26-1/commit/512ec3aa5814afebe9f10ac34e4247c7dcf3f3ed) · [PiP 오류 수정](https://github.com/minjunyeong1/Capston-26-1/commit/3eec5a15bf2795366ff8f0c1d8ce70b28ef56404)

## 코드 구성

- [Frontend](./Frontend/) — Next.js, TypeScript, MediaPipe 기반 학습 화면
- [Backend](./Backend/) — FastAPI 서버

아래 개발 서버 명령은 `Frontend` 폴더에서 실행합니다.

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
