# 메트라이프 변액 아틀라스 · 상담용
index.html 하나로 동작합니다(로고·스타일 내장, 자바스크립트 없음).
배포: 저장소 이름 atlas(Public) → index.html 업로드 → Settings → Pages → Branch main, / (root) → https://chohyunmyung.github.io/atlas/
갱신: 전체 툴에서 ./update.sh 실행 후 docs/customer.html 을 index.html 로 이름 바꿔 재업로드.

## 럭키 레이스 (지점 추첨 게임)
lucky-race/index.html 한 파일로 동작합니다. 그림과 효과음(비명, 함성, 발소리, 자동차 엔진)은 Higgsfield로 만들어 파일 안에 내장했고, 배경음악은 브라우저에서 합성합니다.
Pages 배포 후 주소: https://chohyunmyung.github.io/atlas/lucky-race/
엑셀에서 이름과 추첨권 두 칸을 복사해 붙여넣고 레이스 시작. 1등 확률은 본인 추첨권 ÷ 전체 추첨권이며, 시드와 결과는 추첨 기록에 남습니다.

## 럭키 야바위 (지점 추첨 게임)
lucky-shell/index.html 한 파일로 동작합니다. 라스베이거스 카드 야바위(쓰리카드 몬테) 방식으로, 참가자를 카드 장수만큼 팀으로 나누고 딜러가 황금 에이스를 보여준 뒤 카드를 엎어 섞습니다. 황금 에이스 자리의 팀만 다음 라운드로 올라가고, 한 명이 남으면 우승입니다.
Pages 배포 후 주소: https://chohyunmyung.github.io/atlas/lucky-shell/
우승자는 시작 직전에 암호 난수로 정해지고(확률은 본인 추첨권 ÷ 전체 추첨권), 황금 에이스는 섞는 동안 바꿔치기 없이 실제로 그 카드입니다. 빠른 속도에서는 같은 높이로 스쳐 지나가기와 만났다 되돌아가기, 여러 카드 동시 이동을 섞어 눈으로 따라가기 어렵게 합니다. 공개 단계에서 카드를 누르거나 숫자키로 고를 수 있고, Space를 누르면 바로 공개합니다. 그림과 효과음은 Higgsfield로 만들어 파일 안에 내장했습니다.

## 럭키 룰렛 (지점 추첨 게임)
lucky-roulette/index.html 한 파일로 동작합니다. 추첨권 1장마다 룰렛 1칸에 참가자 이름이 들어가고, 공이 멈춘 칸의 주인공이 당첨입니다(추첨권 합계가 74장을 넘으면 한 사람에 한 칸, 칸 너비가 추첨권에 비례).
Pages 배포 후 주소: https://chohyunmyung.github.io/atlas/lucky-roulette/
당첨자는 공을 던지기 직전에 암호 난수로 정해지고(확률은 본인 추첨권 ÷ 전체 추첨권), 공의 궤적은 출발 각도를 거꾸로 계산해 그 칸에 멈추도록 그립니다. 공이 트랙을 돌다 다이아몬드에 부딪혀 칸 사이를 몇 번 튀고, 가끔 멈춘 척하다 다시 튑니다. 배경과 공 소리는 Higgsfield로 만들었습니다.
