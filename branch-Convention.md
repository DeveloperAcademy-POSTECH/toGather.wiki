
## branch convention
- main : dev로부터 merge를 받는 branch, 출시를 위한 브런치
- dev : feature branch로부터 merge를 받는 branch
- feat : 개인이 작업하는 branch,  feat/"이슈번호"-"task"로 사용한다.
    - 사용예시) feat/25-removeBackButton
    - commit에서 label을 붙여주기 때문에 feat으로 통일한다.
    - fix prefix도 사용하지 않느다.(feat/resolvePbxConflict 처럼 사용하는 것으로 충분함.)

## 논의
1. feat 대신 닉네임을 붙이는 것은 어떤지? ex) Lance/removeBackButton ( mc3, 사이드에서 적용 중 )
- 느낀 효과
  - 누가 작업한 브런치인지 한눈에 파악 가능
  - 브런치 명이 겹칠 일이 없음

2. 이슈 번호 붙이는 것이 필요한지?
- 브런치 생성 전에 이슈를 생성하자는 의미에서 적용하자


