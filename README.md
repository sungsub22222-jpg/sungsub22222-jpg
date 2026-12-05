# 정성섭 · SalesFather

KT 소상공인 컨설턴트. 순천에서 소상공인·자영업 사장님의 매장과 온라인 판매를 돕고,
그 과정에서 반복되는 계산과 계약 문제를 **무료 웹 도구**로 만들어 공개합니다.

- 🧾 KT 공식 소상공인 컨설팅 — 인터넷·TV·AI전화·테이블오더·POS·CCTV
- 🛠 사장님이 바로 쓰는 무료 계산기·비교 도구 제작
- 📍 Suncheon, South Korea

## 만든 것

### 🧮 사장님 계산소 — 소상공인 실무 계산기 10종
배달앱 수수료·카드 수수료·원가율·손익분기점·주휴수당·4대보험·퇴직금·연차수당·부가세·임대료 비중을
회원가입 없이 1분 안에 계산합니다.

[![Live](https://img.shields.io/badge/live-sajang--calc.salesfather.workers.dev-1d4fd7)](https://sajang-calc.salesfather.workers.dev)

- 라이브: **https://sajang-calc.salesfather.workers.dev**
- 코드: [sajang-calc](https://github.com/sungsub22222-jpg/sajang-calc)

### 💳 PG비교소 — PG 수수료 비교·계약 점검
연매출 구간과 월 카드매출만 넣으면 PG 6개사(KG이니시스·헥토파이낸셜·토스페이먼츠·NHN KCP·나이스페이·카카오페이)의
월·연간 예상 수수료를 비교합니다. 악덕 PG 계약 판별 체크리스트도 함께.

[![Live](https://img.shields.io/badge/live-pg--compare.salesfather.workers.dev-4f46e5)](https://pg-compare.salesfather.workers.dev)

- 라이브: **https://pg-compare.salesfather.workers.dev**
- 코드: [pg-compare](https://github.com/sungsub22222-jpg/pg-compare)

## 만드는 방식

정적 HTML + Tailwind CSS + 바닥부터 짠 JavaScript. 서버도, 회원가입도, 개인정보 수집도 없습니다.
계산은 전부 방문자 브라우저 안에서 끝나고, 사이트는 Cloudflare Workers로 배포합니다.

## 연락

- 메일: salesfather@naver.com
- 블로그: [m.blog.naver.com/salesfather](https://m.blog.naver.com/salesfather)
- 스레드: [@bizinfra.kr](https://www.threads.com/@bizinfra.kr)
