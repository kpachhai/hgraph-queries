Total so far: 23,502,525

```
# HTS transactions in 2025
# Window (UTC): [2025-01-01, 2026-01-01)
query HTS_2025 {
  total: transaction_aggregate(where: { type: { _in: [29,31,32,33,34,35,36,37,38,39,40,41,45,46,47,53,57,58,59,60] }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenCreation: transaction_aggregate(where: { type: { _eq: 29 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenFreeze:   transaction_aggregate(where: { type: { _eq: 31 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenUnfreeze: transaction_aggregate(where: { type: { _eq: 32 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenGrantKyc: transaction_aggregate(where: { type: { _eq: 33 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenRevokeKyc:transaction_aggregate(where: { type: { _eq: 34 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenDelete:   transaction_aggregate(where: { type: { _eq: 35 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenUpdate:   transaction_aggregate(where: { type: { _eq: 36 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenMint:     transaction_aggregate(where: { type: { _eq: 37 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenBurn:     transaction_aggregate(where: { type: { _eq: 38 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenWipe:     transaction_aggregate(where: { type: { _eq: 39 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenAssociate:transaction_aggregate(where: { type: { _eq: 40 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenDissociate:transaction_aggregate(where: { type: { _eq: 41 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenFeeScheduleUpdate: transaction_aggregate(where: { type: { _eq: 45 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenPause:    transaction_aggregate(where: { type: { _eq: 46 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenUnpause:  transaction_aggregate(where: { type: { _eq: 47 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenUpdateNfts:transaction_aggregate(where: { type: { _eq: 53 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenReject:   transaction_aggregate(where: { type: { _eq: 57 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenAirdrop:  transaction_aggregate(where: { type: { _eq: 58 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenCancelAirdrop: transaction_aggregate(where: { type: { _eq: 59 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
  tokenClaimAirdrop:  transaction_aggregate(where: { type: { _eq: 60 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }) { aggregate { count } }
}
```

```
# HTS transactions in 2024
# Window (UTC): [2024-01-01, 2025-01-01)
query HTS_2024 {
  total: transaction_aggregate(where: { type: { _in: [29,31,32,33,34,35,36,37,38,39,40,41,45,46,47,53,57,58,59,60] }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenCreation: transaction_aggregate(where: { type: { _eq: 29 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenFreeze:   transaction_aggregate(where: { type: { _eq: 31 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenUnfreeze: transaction_aggregate(where: { type: { _eq: 32 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenGrantKyc: transaction_aggregate(where: { type: { _eq: 33 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenRevokeKyc:transaction_aggregate(where: { type: { _eq: 34 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenDelete:   transaction_aggregate(where: { type: { _eq: 35 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenUpdate:   transaction_aggregate(where: { type: { _eq: 36 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenMint:     transaction_aggregate(where: { type: { _eq: 37 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenBurn:     transaction_aggregate(where: { type: { _eq: 38 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenWipe:     transaction_aggregate(where: { type: { _eq: 39 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenAssociate:transaction_aggregate(where: { type: { _eq: 40 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenDissociate:transaction_aggregate(where: { type: { _eq: 41 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenFeeScheduleUpdate: transaction_aggregate(where: { type: { _eq: 45 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenPause:    transaction_aggregate(where: { type: { _eq: 46 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenUnpause:  transaction_aggregate(where: { type: { _eq: 47 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenUpdateNfts:transaction_aggregate(where: { type: { _eq: 53 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenReject:   transaction_aggregate(where: { type: { _eq: 57 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenAirdrop:  transaction_aggregate(where: { type: { _eq: 58 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenCancelAirdrop: transaction_aggregate(where: { type: { _eq: 59 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
  tokenClaimAirdrop:  transaction_aggregate(where: { type: { _eq: 60 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }) { aggregate { count } }
}
```

```
# HTS transactions in 2023
# Window (UTC): [2023-01-01, 2024-01-01)
query HTS_2023 {
  total: transaction_aggregate(where: { type: { _in: [29,31,32,33,34,35,36,37,38,39,40,41,45,46,47,53,57,58,59,60] }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenCreation: transaction_aggregate(where: { type: { _eq: 29 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenFreeze:   transaction_aggregate(where: { type: { _eq: 31 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenUnfreeze: transaction_aggregate(where: { type: { _eq: 32 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenGrantKyc: transaction_aggregate(where: { type: { _eq: 33 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenRevokeKyc:transaction_aggregate(where: { type: { _eq: 34 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenDelete:   transaction_aggregate(where: { type: { _eq: 35 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenUpdate:   transaction_aggregate(where: { type: { _eq: 36 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenMint:     transaction_aggregate(where: { type: { _eq: 37 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenBurn:     transaction_aggregate(where: { type: { _eq: 38 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenWipe:     transaction_aggregate(where: { type: { _eq: 39 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenAssociate:transaction_aggregate(where: { type: { _eq: 40 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenDissociate:transaction_aggregate(where: { type: { _eq: 41 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenFeeScheduleUpdate: transaction_aggregate(where: { type: { _eq: 45 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenPause:    transaction_aggregate(where: { type: { _eq: 46 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenUnpause:  transaction_aggregate(where: { type: { _eq: 47 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenUpdateNfts:transaction_aggregate(where: { type: { _eq: 53 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenReject:   transaction_aggregate(where: { type: { _eq: 57 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenAirdrop:  transaction_aggregate(where: { type: { _eq: 58 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenCancelAirdrop: transaction_aggregate(where: { type: { _eq: 59 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  tokenClaimAirdrop:  transaction_aggregate(where: { type: { _eq: 60 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
}
```

```
# HTS transactions in 2022
# Window (UTC): [2022-01-01, 2023-01-01)
query HTS_2022 {
  total: transaction_aggregate(where: { type: { _in: [29,31,32,33,34,35,36,37,38,39,40,41,45,46,47,53,57,58,59,60] }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenCreation: transaction_aggregate(where: { type: { _eq: 29 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenFreeze:   transaction_aggregate(where: { type: { _eq: 31 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenUnfreeze: transaction_aggregate(where: { type: { _eq: 32 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenGrantKyc: transaction_aggregate(where: { type: { _eq: 33 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenRevokeKyc:transaction_aggregate(where: { type: { _eq: 34 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenDelete:   transaction_aggregate(where: { type: { _eq: 35 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenUpdate:   transaction_aggregate(where: { type: { _eq: 36 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenMint:     transaction_aggregate(where: { type: { _eq: 37 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenBurn:     transaction_aggregate(where: { type: { _eq: 38 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenWipe:     transaction_aggregate(where: { type: { _eq: 39 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenAssociate:transaction_aggregate(where: { type: { _eq: 40 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenDissociate:transaction_aggregate(where: { type: { _eq: 41 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenFeeScheduleUpdate: transaction_aggregate(where: { type: { _eq: 45 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenPause:    transaction_aggregate(where: { type: { _eq: 46 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenUnpause:  transaction_aggregate(where: { type: { _eq: 47 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenUpdateNfts:transaction_aggregate(where: { type: { _eq: 53 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenReject:   transaction_aggregate(where: { type: { _eq: 57 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenAirdrop:  transaction_aggregate(where: { type: { _eq: 58 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenCancelAirdrop: transaction_aggregate(where: { type: { _eq: 59 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  tokenClaimAirdrop:  transaction_aggregate(where: { type: { _eq: 60 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000" } }) { aggregate { count } }
}
```

```
# HTS transactions in 2021
# Window (UTC): [2021-01-01, 2022-01-01)
query HTS_2021 {
  total: transaction_aggregate(where: { type: { _in: [29,31,32,33,34,35,36,37,38,39,40,41,45,46,47,53,57,58,59,60] }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenCreation: transaction_aggregate(where: { type: { _eq: 29 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenFreeze:   transaction_aggregate(where: { type: { _eq: 31 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenUnfreeze: transaction_aggregate(where: { type: { _eq: 32 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenGrantKyc: transaction_aggregate(where: { type: { _eq: 33 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenRevokeKyc:transaction_aggregate(where: { type: { _eq: 34 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenDelete:   transaction_aggregate(where: { type: { _eq: 35 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenUpdate:   transaction_aggregate(where: { type: { _eq: 36 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenMint:     transaction_aggregate(where: { type: { _eq: 37 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenBurn:     transaction_aggregate(where: { type: { _eq: 38 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenWipe:     transaction_aggregate(where: { type: { _eq: 39 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenAssociate:transaction_aggregate(where: { type: { _eq: 40 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenDissociate:transaction_aggregate(where: { type: { _eq: 41 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenFeeScheduleUpdate: transaction_aggregate(where: { type: { _eq: 45 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenPause:    transaction_aggregate(where: { type: { _eq: 46 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenUnpause:  transaction_aggregate(where: { type: { _eq: 47 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenUpdateNfts:transaction_aggregate(where: { type: { _eq: 53 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenReject:   transaction_aggregate(where: { type: { _eq: 57 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenAirdrop:  transaction_aggregate(where: { type: { _eq: 58 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenCancelAirdrop: transaction_aggregate(where: { type: { _eq: 59 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  tokenClaimAirdrop:  transaction_aggregate(where: { type: { _eq: 60 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
}
```

```
# HTS transactions in 2020
# Window (UTC): [2020-01-01, 2021-01-01)
query HTS_2020 {
  total: transaction_aggregate(where: { type: { _in: [29,31,32,33,34,35,36,37,38,39,40,41,45,46,47,53,57,58,59,60] }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenCreation: transaction_aggregate(where: { type: { _eq: 29 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenFreeze:   transaction_aggregate(where: { type: { _eq: 31 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenUnfreeze: transaction_aggregate(where: { type: { _eq: 32 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenGrantKyc: transaction_aggregate(where: { type: { _eq: 33 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenRevokeKyc:transaction_aggregate(where: { type: { _eq: 34 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenDelete:   transaction_aggregate(where: { type: { _eq: 35 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenUpdate:   transaction_aggregate(where: { type: { _eq: 36 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenMint:     transaction_aggregate(where: { type: { _eq: 37 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenBurn:     transaction_aggregate(where: { type: { _eq: 38 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenWipe:     transaction_aggregate(where: { type: { _eq: 39 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenAssociate:transaction_aggregate(where: { type: { _eq: 40 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenDissociate:transaction_aggregate(where: { type: { _eq: 41 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenFeeScheduleUpdate: transaction_aggregate(where: { type: { _eq: 45 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenPause:    transaction_aggregate(where: { type: { _eq: 46 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenUnpause:  transaction_aggregate(where: { type: { _eq: 47 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenUpdateNfts:transaction_aggregate(where: { type: { _eq: 53 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenReject:   transaction_aggregate(where: { type: { _eq: 57 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenAirdrop:  transaction_aggregate(where: { type: { _eq: 58 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenCancelAirdrop: transaction_aggregate(where: { type: { _eq: 59 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  tokenClaimAirdrop:  transaction_aggregate(where: { type: { _eq: 60 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
}
```