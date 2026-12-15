---
name: predeploy-check
description: TIL Board를 푸시하거나 배포하기 전에 린트, 빌드, 비밀키 노출, README, 공개 주소 접속을 점검하고 결과를 표로 보고한다. "배포 전 점검", "푸시해도 돼?", "제출 전 확인" 요청에 사용한다.
---

# 배포 전 점검

아래 순서대로 실행하고 결과만 보고한다. 문제를 찾아도 바로 고치지 말고, 사용자가 승인하면 고친다.

## 점검 항목

1. **린트:** `npm run lint`에 오류가 없어야 한다.
2. **빌드:** `npm run build`가 성공해야 한다.
3. **환경변수 파일:** `git ls-files .env .env.local .env.production` 결과가 비어 있어야 한다.
4. **비밀키 노출:** 아래 명령의 결과가 비어 있어야 한다. 발견하면 키 값은 출력하지 말고 파일 이름과 줄 번호만 알린다.

   ```bash
   git grep -nE "sb_secret_[A-Za-z0-9_-]{10,}|eyJ[A-Za-z0-9_-]{20,}\.[A-Za-z0-9_-]{20,}" -- ":!package-lock.json" | cut -d: -f1,2
   ```

5. **README:** 주제, 실행 방법, 배포 주소가 들어 있고, create-next-app 기본 문구가 남아 있지 않아야 한다.
6. **공개 주소:** README의 배포 주소가 로그인 없이 200으로 열려야 한다. `vercel.com/login`이나 `vercel.com/sso-api`로 넘어가면 실패다. 배포본용 주소가 아니라 대표 주소를 써야 한다.

   ```bash
   curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://grapefruit2589.vercel.app/
   ```

## 보고 형식

| 항목 | 결과 | 근거 |
|---|---|---|
| 린트 | 통과 / 실패 | 핵심 로그 한 줄 |

마지막 줄에 "푸시 가능" 또는 "수정 필요: (항목)"을 적는다. 실행하지 못한 항목은 통과로 적지 말고 "확인 못 함"으로 적는다.

커밋, 푸시, 배포는 하지 않는다 (CLAUDE.md 작업 규칙 9).
