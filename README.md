# 메트라이프 변액 아틀라스 · 상담용
index.html 하나로 동작합니다(로고·스타일 내장, 자바스크립트 없음).
배포: 저장소 이름 atlas(Public) → index.html 업로드 → Settings → Pages → Branch main, / (root) → https://chohyunmyung.github.io/atlas/
갱신: 전체 툴에서 ./update.sh 실행 후 docs/customer.html 을 index.html 로 이름 바꿔 재업로드.

## 럭키 레이스 (지점 추첨 게임)
lucky-race/index.html 한 파일로 동작합니다. 그림과 효과음(비명, 함성, 발소리, 자동차 엔진)은 Higgsfield로 만들어 파일 안에 내장했고, 배경음악은 브라우저에서 합성합니다.
Pages 배포 후 주소: https://chohyunmyung.github.io/atlas/lucky-race/
엑셀에서 이름과 추첨권 두 칸을 복사해 붙여넣고 레이스 시작. 1등 확률은 본인 추첨권 ÷ 전체 추첨권이며, 시드와 결과는 추첨 기록에 남습니다.

## 럭키 야바위 (지점 추첨 게임)
lucky-shell/index.html 한 파일로 동작합니다. 참가자를 컵 수만큼 팀으로 나누고 황금 공이 든 컵을 섞어, 공이 멈춘 컵의 팀만 다음 라운드로 올라갑니다. 한 명이 남으면 우승입니다.
Pages 배포 후 주소: https://chohyunmyung.github.io/atlas/lucky-shell/
우승자는 시작 직전에 암호 난수로 정해지고(확률은 본인 추첨권 ÷ 전체 추첨권), 공은 섞는 동안 실제로 그 컵 안에 있어 끝까지 따라가면 맞힐 수 있습니다. 공개 단계에서 컵을 누르거나 숫자키로 고를 수 있고, Space를 누르면 바로 공개합니다. 그림과 효과음은 Higgsfield로 만들어 파일 안에 내장했습니다.
