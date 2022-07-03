1.    Polkadot wallet : [폴카닷 js 지갑 다운로드 주소](https://polkadot.js.org/extension/)

2.    [Rococo testnet faucet 링크](https://app.element.io/#/room/#rococo-faucet:matrix.org) 에서 100 ROC를 지갑으로 받아봅시다.
"drip! (지갑 주소)" 명령어로 받을 수 있습니다.

3.    [ink playground](https://ink-playground.substrate.io/) 에서 컴파일 후 .contract 파일 다운로드

4.    [polkadot js apps](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Frococo-rpc.polkadot.io#/explorer)에 접속 후 account -> Teleport -> Contract parachain으로 faucet (roc) 전송

5.    Contract parachain으로 넘어와서 Developer -> smart contract -> upload & deploy code를 통해 (3)에서 받은 .contract 파일 배포

6.    테스트