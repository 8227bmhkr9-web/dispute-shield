# 배포 안내 — 억울함 반박기 (웹 버전)

`index.html` 단일 파일입니다. 외부 라이브러리·폰트·이미지를 불러오지 않으므로 어디에 올려도 그대로 동작합니다.

## 1. 올리기 전에 채울 값

`index.html` 안의 `LINKS` 객체 네 개만 바꾸면 결제·신청 흐름이 열립니다.

```js
const LINKS = {
  toss:  '{{TOSS_LINK}}',      // 토스 송금 링크 (예: https://toss.me/아이디)
  kakao: '{{KAKAO_LINK}}',     // 카카오페이 송금 링크
  form:  '{{FORM_LINK}}',      // 신청 폼 (구글폼·네이버폼)
  email: '{{CONTACT_EMAIL}}'   // 문의 메일
};
```

- 값이 `{{...}}`인 동안 버튼은 **"준비 중"** 으로 표시되고, 누르면 안내 문구가 뜹니다. 그대로 올려도 깨지지 않고 무료 기능은 정상 동작합니다.
- `<meta property="og:url" content="{{배포주소}}">`도 실제 주소로 바꿔 주세요.
- 푸터의 문의 메일은 `LINKS.email`에서 자동으로 채워집니다.

## 2. GitHub Pages

```bash
# 새 저장소를 만들고 이 폴더만 올리는 경우
cd projects/dispute-shield-web
git init
git add index.html
git commit -m "dispute shield web"
git branch -M main
git remote add origin https://github.com/<아이디>/<저장소>.git
git push -u origin main
```

저장소 → Settings → Pages → Source를 `Deploy from a branch` → `main` / `root` 로 지정하면
`https://<아이디>.github.io/<저장소>/` 에서 열립니다. 반영까지 1~2분 걸립니다.

## 3. Vercel

1. vercel.com → Add New → Project → 저장소 연결
2. Framework Preset: **Other**, Root Directory: `projects/dispute-shield-web`
3. Deploy → `https://<프로젝트>.vercel.app`

도메인을 붙이려면 프로젝트 → Settings → Domains.

## 4. 배포 후 확인할 것 (5분)

- [ ] 휴대폰에서 열어 유형 9개가 모두 눌리는지
- [ ] 유형/금액을 바꾸면 "어디로 보내야 하나요" 1·2순위 접수처가 같이 바뀌는지 (50만 원 기준)
- [ ] 접수처 카드의 바로가기 링크가 새 창에서 공식 사이트로 열리는지
- [ ] 금액에 숫자를 넣으면 콤마가 붙는지
- [ ] "전체 선택 · 복사"가 실제로 복사되는지 (아이폰 사파리 포함)
- [ ] 두 번째 탭에서 미리보기가 입력값에 따라 바뀌는지
- [ ] "정식 발급 신청하기" → 모달이 열리고 닫히는지
- [ ] 다크 모드(iPhone 설정 → 디스플레이)에서 글자가 읽히는지
- [ ] 결제 링크 4개가 실제로 열리는지 (준비 중이면 안내 문구가 뜨는지)

## 5. 운영 문구 확정 필요

모달의 아래 문구는 **초안**입니다. 실제 운영 방식으로 확정한 뒤 수정하세요.

- 처리 시간 (현재: 명시 없음 → "24시간 안에" 등으로 정하면 전환율이 올라갑니다)
- 하루 접수 건수 제한 여부
- 환불 규정 (서식 발급 후에는 환불이 어려우므로 사전 고지 필요)
- 개인정보 파기 기간 (현재 30일로 적혀 있음)
- 사업자 정보·통신판매업 신고 번호 (유료 판매를 계속할 경우 표시 의무가 생깁니다)

## 6. 하지 말아야 할 것

- "환불 보장", "승률", "무조건" 같은 문구 추가 금지 — 표시광고법상 문제가 되고, 무엇보다 이 제품의 신뢰가 사라집니다.
- 후기·수치를 지어내지 마세요. 실제 접수 사례가 쌓이면 그때 실제 숫자로 쓰세요.
- 법령이 개정되면 `CASES`의 조항·수치를 갱신하세요. 특히 `14일 / 7일 / 6개월 / 10% / 50만 원`.
