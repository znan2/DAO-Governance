# DAO-Governance

토큰 스테이킹으로 투표권을 얻는 업그레이드형(UUPS) DAO 거버넌스 컨트랙트입니다. V3에 **의도적으로 취약점을 넣고**, 그 공격을 Foundry 테스트로 재현했습니다.

> [!WARNING]
> 학습용 코드입니다. 감사(audit)를 받지 않았고, 알려진 취약점이 들어 있습니다. 실제 자산에 쓰지 마세요.

## 구성

| 버전 | 내용 |
|---|---|
| V1 | 안건 생성 · 찬성/반대/기권 투표 · 결과 확정 · 기권 최다나 동표일 때 재투표. 투표권은 토큰 잔고 |
| V2 | 투표 기간 3일, `reinitializer(2)`로 업그레이드 |
| V3 | 투표권을 **스테이킹 수량**으로 변경. CEI 순서와 Pull-over-Push 출금, 긴급 정지와 긴급 출금, `multicall`(delegatecall) 추가 |

- 프록시: ERC1967 구현 슬롯을 쓰도록 직접 만든 `DaoProxy` 뒤에서 V1 → V2 → V3 순서로 업그레이드합니다. 업그레이드는 소유자가 `approveUpgrade()`로 승인한 뒤에만 됩니다.
- 토큰: `WAYToken`(ERC20, 발행량 1,000개).

## 취약점

재현 테스트는 [`dao/test/Exploit.t.sol`](dao/test/Exploit.t.sol)에 있습니다.

### 1. 중복 투표 (의도적으로 넣은 취약점)
V3의 `vote()`에서 `hasVoted` 검사를 지웠습니다. 기록은 남기지만 확인하지 않아서, 같은 스테이킹으로 몇 번이든 투표할 수 있습니다.

- `testDoubleVoting`: 100개를 맡긴 공격자가 4번 투표해 찬성 400표를 만들고, 300개를 맡긴 반대 투표자를 이겨 안건을 통과시킵니다.
- `testDoubleVotingInOneTxViaMulticall`: `multicall`이 자기 자신을 delegatecall하므로, 한 트랜잭션 안에서 `vote`를 10번 묶어 찬성 1,000표를 만듭니다.
- 고치는 법: `require(!hasVoted[_proposalId][msg.sender], "Already voted");`를 되살립니다.

### 2. 추가 스테이킹 시 보상 기준 시각이 갱신되지 않음 (나중에 찾은 버그)
`stakedTimestamp`는 잔고가 0일 때 첫 스테이킹 시각만 기록합니다. `unstake()`는 이 시각부터 7일이 지났으면 **빼는 수량 전체**에 10% 보상을 붙입니다.

- `testRewardTimestampNotResetOnTopUp`: 1개를 7일 맡긴 뒤 400개를 더 맡기고 곧바로 401개를 빼면, 원금 401개에 보상 40.1개를 받습니다. 7일을 채운 것은 1개뿐이므로 정상 보상은 0.1개입니다.
- 고치는 법: 추가 스테이킹 때 보상을 먼저 정산하거나, 예치분마다 시각을 따로 기록합니다.

## 실행

```bash
git clone --recurse-submodules https://github.com/znan2/DAO-Governance.git
cd DAO-Governance/dao
forge test
```

테스트 16개(기능 13개, 취약점 재현 3개)가 통과합니다.

배포 스크립트는 키를 환경 변수로 받습니다.

```bash
PRIVATE_KEY=<배포 키> forge script script/DaoGovernance.s.sol --rpc-url <RPC 주소> --broadcast
```

## 구조

```
dao/
  src/     DaoGovernanceV1~V3, DaoProxy, WAYToken
  test/    기능 테스트, Exploit.t.sol(취약점 재현)
  script/  프록시 배포와 V1 → V3 업그레이드
```
