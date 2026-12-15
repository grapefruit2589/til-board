# 오늘 배운 한 줄 (TIL Board)

닉네임과 오늘 배운 것 한 줄을 남기면, 모두의 기록이 최신순으로 보이는 웹앱입니다.

- **배포 주소:** https://grapefruit2589.vercel.app/ (로그인 없이 접속)
- **AI 활용 기록:** [AI_USAGE.md](./AI_USAGE.md)

## 해결하려는 문제

배운 것을 길게 정리하려면 부담스러워 기록을 미루고 잊기 쉽습니다. 회원가입 없이 하루 한 줄만 적게 해서 기록의 부담을 줄였습니다.

## 주요 기능

1. **글 작성:** 닉네임(1~20자)과 한 줄 메모(1~140자) 저장
2. **목록 조회:** 최근 글 50개를 최신순으로 표시, 작성 즉시 반영
3. **입력 검증:** 빈 값, 글자 수 초과, 직전 글과 같은 내용을 거부하고 이유를 안내

익명 서비스라 작성자를 확인할 수 없어 수정·삭제 기능은 두지 않았습니다.

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 프런트엔드 | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| 백엔드 | Next.js Server Actions, 서버 컴포넌트 |
| 데이터베이스 | Supabase (PostgreSQL, RLS) |
| 배포 | Vercel |

## 폴더 구조

| 파일 | 역할 |
|---|---|
| `app/page.tsx` | 메인 화면 |
| `app/actions.ts` | 글 저장 서버 로직 (검증, 중복 확인, 오류 처리) |
| `components/PostForm.tsx` | 글 작성 폼 |
| `components/PostList.tsx` | 최근 기록 목록 (서버에서 조회) |
| `lib/validation.ts` | 입력 검증 규칙 |
| `lib/supabase.ts` | Supabase 연결 |
| `supabase/schema.sql` | 테이블, 권한, RLS, 중복 방지 트리거 |

## 실행 방법

Node.js 20.9 이상이 필요합니다.

1. 저장소를 받고 패키지를 설치합니다.

   ```bash
   git clone https://github.com/grapefruit2589/til-board.git
   cd til-board
   npm install
   ```

2. Supabase 프로젝트를 만들고 SQL Editor에서 `supabase/schema.sql` 전체를 실행합니다.
3. `.env.local.example`을 `.env.local`로 복사하고 값을 채웁니다.

   ```
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
   ```

4. 개발 서버를 켜고 http://localhost:3000 에 접속합니다.

   ```bash
   npm run dev
   ```

## 보안

- 공개용(publishable) 키만 사용하고, 비밀키(service_role)는 사용하지 않습니다.
- `.env.local`은 `.gitignore`로 제외합니다. 배포 환경의 값은 Vercel 환경변수로 관리합니다.
- RLS와 테이블 권한으로 조회와 추가만 허용하고, 수정과 삭제는 막습니다.
- 입력값은 서버와 DB 양쪽에서 검증합니다.
