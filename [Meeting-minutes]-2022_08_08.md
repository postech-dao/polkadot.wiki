1. 진행상황 공유
- 이진우 : interact 구현 draft는 마무리 단계, 서버 작업 시작
- 박윤서 : treasury 구현은 했으나 테스트 아직, light client은 아직 구현 남음
    - light client는 treasury에서 트랜잭션으로 보낸 merkle proof을 verification 
    - light client는 머클루트의 리스트를 가지고 있음 validator set을 들고 있음
    - update는 block list에 append
    - colony에서 treasury로 트랜잭션 보낼 때 
- 김현우 : deno-core 알아보고 있었음
- 이수찬 : 내용 follow-up

2. 이번주 마무리 해야할 것
- 이진우, 김현우 : deno server 띄우기, deno server와 interact하는 rust 함수 구현(함수 목록은 주중에 준하님이)
- 박윤서 : light client, treasury 구현 마무리
- 이수찬 : 준하님이 고민 후 assign