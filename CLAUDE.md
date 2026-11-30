# 보험료정산 프로그램 저장소 — 작업 규칙

`index.html` 은 https://jinolabor.github.io/settlement/ 로 TEAM JINO 구성원에게 바로 배포되는 **로그인 포장본**이다(비밀번호 화면 + 암호화된 본문). 잠금 없는 원본을 올리지 않는다.

## 공용 로그인 (TEAM JINO 첫 화면과 함께)

로그인 화면 스크립트에 `const PK='jinoPortal'` 부분(jpGet·jpSet·jpOff, 복원 때 공용 로그인 쓰기, `SK+'_on'` 로그아웃 표시)이 있다. 한 곳(첫 화면 https://jinolabor.github.io/ 또는 다른 TEAM JINO 프로그램)에서 로그인하면 12시간 동안 비밀번호 없이 열린다. 포장본을 다시 만들 때 이 부분을 지우지 않는다(넣는 코드: 근로계약서 원본 저장소 `tools/sso.py` 의 `patch(html, 'jinoSession')`).

## 용어

사무소 구성원은 '직원'이 아니라 'TEAM JINO'(구성원)로 쓴다.

## 왼쪽 이동 막대

로그인 포장본의 로더 스크립트에 풀린 본문 끝에 `<script src="/jino-nav.js">` 를 넣는 부분이 있다(TEAM JINO 다른 프로그램으로 가는 왼쪽 막대, 파일은 jinolabor/jinolabor.github.io 의 `jino-nav.js`). 포장본을 다시 만들 때 지우지 않는다(넣는 코드: 근로계약서 원본 저장소 `tools/sso.py` 의 `nav(html)`).
