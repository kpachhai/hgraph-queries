Total so far: 80,246,135

```
# HSCS transactions in 2025
# Window (UTC): [2025-01-01, 2026-01-01)
query HSCS_2025 {
  total: transaction_aggregate(
    where: {
      type: { _in: [7, 8, 9, 22, 50] }
      consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" }
    }
  ) { aggregate { count } }

  contractCall: transaction_aggregate(
    where: { type: { _eq: 7 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }
  ) { aggregate { count } }

  contractCreate: transaction_aggregate(
    where: { type: { _eq: 8 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }
  ) { aggregate { count } }

  contractUpdate: transaction_aggregate(
    where: { type: { _eq: 9 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }
  ) { aggregate { count } }

  contractDelete: transaction_aggregate(
    where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }
  ) { aggregate { count } }

  ethereumTx: transaction_aggregate(
    where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1735689600000000000", _lt: "1767225600000000000" } }
  ) { aggregate { count } }
}
```

```
# HSCS transactions in 2024
# Window (UTC): [2024-01-01, 2025-01-01)
query HSCS_2024 {
  total: transaction_aggregate(
    where: {
      type: { _in: [7, 8, 9, 22, 50] }
      consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" }
    }
  ) { aggregate { count } }

  contractCall: transaction_aggregate(
    where: { type: { _eq: 7 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }
  ) { aggregate { count } }

  contractCreate: transaction_aggregate(
    where: { type: { _eq: 8 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }
  ) { aggregate { count } }

  contractUpdate: transaction_aggregate(
    where: { type: { _eq: 9 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }
  ) { aggregate { count } }

  contractDelete: transaction_aggregate(
    where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }
  ) { aggregate { count } }

  ethereumTx: transaction_aggregate(
    where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1704067200000000000", _lt: "1735689600000000000" } }
  ) { aggregate { count } }
}

```

```
# HSCS transactions in 2023
# Window (UTC): [2023-01-01, 2024-01-01)
query HSCS_2023 {
  total: transaction_aggregate(
    where: { type: { _in: [7, 8, 9, 22, 50] }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }
  ) { aggregate { count } }

  contractCall:  transaction_aggregate(where: { type: { _eq: 7  }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  contractCreate:transaction_aggregate(where: { type: { _eq: 8  }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  contractUpdate:transaction_aggregate(where: { type: { _eq: 9  }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  contractDelete:transaction_aggregate(where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
  ethereumTx:   transaction_aggregate(where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1672531200000000000", _lt: "1704067200000000000" } }) { aggregate { count } }
}
```

```
# HSCS transactions in 2022
# Window (UTC): [2022-01-01, 2023-01-01)
query HSCS_2022 {
  total: transaction_aggregate(
    where: { type: { _in: [7, 8, 9, 22, 50] }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }
  ) { aggregate { count } }

  contractCall:  transaction_aggregate(where: { type: { _eq: 7  }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  contractCreate:transaction_aggregate(where: { type: { _eq: 8  }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  contractUpdate:transaction_aggregate(where: { type: { _eq: 9  }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  contractDelete:transaction_aggregate(where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
  ethereumTx:   transaction_aggregate(where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1640995200000000000", _lt: "1672531200000000000" } }) { aggregate { count } }
}
```

```
# HSCS transactions in 2021
# Window (UTC): [2021-01-01, 2022-01-01)
query HSCS_2021 {
  total: transaction_aggregate(
    where: { type: { _in: [7, 8, 9, 22, 50] }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }
  ) { aggregate { count } }

  contractCall:  transaction_aggregate(where: { type: { _eq: 7  }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  contractCreate:transaction_aggregate(where: { type: { _eq: 8  }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  contractUpdate:transaction_aggregate(where: { type: { _eq: 9  }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  contractDelete:transaction_aggregate(where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
  ethereumTx:   transaction_aggregate(where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1609459200000000000", _lt: "1640995200000000000" } }) { aggregate { count } }
}
```

```
# HSCS transactions in 2020
# Window (UTC): [2020-01-01, 2021-01-01)
query HSCS_2020 {
  total: transaction_aggregate(
    where: { type: { _in: [7, 8, 9, 22, 50] }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }
  ) { aggregate { count } }

  contractCall:  transaction_aggregate(where: { type: { _eq: 7  }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  contractCreate:transaction_aggregate(where: { type: { _eq: 8  }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  contractUpdate:transaction_aggregate(where: { type: { _eq: 9  }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  contractDelete:transaction_aggregate(where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
  ethereumTx:   transaction_aggregate(where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1577836800000000000", _lt: "1609459200000000000" } }) { aggregate { count } }
}
```

```
# HSCS transactions in 2019
# Window (UTC): [2019-01-01, 2020-01-01)
query HSCS_2019 {
  total: transaction_aggregate(
    where: { type: { _in: [7, 8, 9, 22, 50] }, consensus_timestamp: { _gte: "1546300800000000000", _lt: "1577836800000000000" } }
  ) { aggregate { count } }

  contractCall:  transaction_aggregate(where: { type: { _eq: 7  }, consensus_timestamp: { _gte: "1546300800000000000", _lt: "1577836800000000000" } }) { aggregate { count } }
  contractCreate:transaction_aggregate(where: { type: { _eq: 8  }, consensus_timestamp: { _gte: "1546300800000000000", _lt: "1577836800000000000" } }) { aggregate { count } }
  contractUpdate:transaction_aggregate(where: { type: { _eq: 9  }, consensus_timestamp: { _gte: "1546300800000000000", _lt: "1577836800000000000" } }) { aggregate { count } }
  contractDelete:transaction_aggregate(where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1546300800000000000", _lt: "1577836800000000000" } }) { aggregate { count } }
  ethereumTx:   transaction_aggregate(where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1546300800000000000", _lt: "1577836800000000000" } }) { aggregate { count } }
}
```

```
# HSCS (EVM + contract service) transactions in 2018
# Types included: 7=contractCall, 8=contractCreate, 9=contractUpdate, 22=contractDelete, 50=ethereumTransaction
# Window (UTC): [2018-01-01T00:00:00Z, 2019-01-01T00:00:00Z)
query HSCS_2018 {
  total: transaction_aggregate(
    where: {
      type: { _in: [7, 8, 9, 22, 50] }
      consensus_timestamp: { _gte: "1514764800000000000", _lt: "1546300800000000000" }
    }
  ) { aggregate { count } }

  contractCall: transaction_aggregate(
    where: { type: { _eq: 7 }, consensus_timestamp: { _gte: "1514764800000000000", _lt: "1546300800000000000" } }
  ) { aggregate { count } }

  contractCreate: transaction_aggregate(
    where: { type: { _eq: 8 }, consensus_timestamp: { _gte: "1514764800000000000", _lt: "1546300800000000000" } }
  ) { aggregate { count } }

  contractUpdate: transaction_aggregate(
    where: { type: { _eq: 9 }, consensus_timestamp: { _gte: "1514764800000000000", _lt: "1546300800000000000" } }
  ) { aggregate { count } }

  contractDelete: transaction_aggregate(
    where: { type: { _eq: 22 }, consensus_timestamp: { _gte: "1514764800000000000", _lt: "1546300800000000000" } }
  ) { aggregate { count } }

  ethereumTx: transaction_aggregate(
    where: { type: { _eq: 50 }, consensus_timestamp: { _gte: "1514764800000000000", _lt: "1546300800000000000" } }
  ) { aggregate { count } }
}
```