# Minimal claims and responses

The February 28 files use a small selection of columns to illustrate 12 claims and their matching responses. Two claims have two service lines each, so each file contains 14 rows of data.

Open the [claim requests](contoso_claim_requests_20240228.tsv) and [claim responses](contoso_claim_responses_20240228.tsv) side by side. Filter both files by `claimId` and use `seq` to match each service line.

## Follow a two-line claim

For `SYN-2024-0001`, the first service applies entirely to the deductible. The second service accounts for the rest of the deductible and the full plan benefit.

| Service line | Charge | Applied to deductible | Plan benefit |
| --- | ---: | ---: | ---: |
| 1 | $300 | $300 | $0 |
| 2 | $450 | $200 | $250 |
| **Claim total** | **$750** | **$500** | **$250** |

The $750 claim total appears on both request rows. To reconcile the claim, add the two line charges and compare the sum with either row's header total. Adding the header totals would count the claim twice.

## Compare four $150 requests

| Claim ID | What happened | Payment |
| --- | --- | ---: |
| `SYN-2024-0002` | The plan covered the full charge. | $150 |
| `SYN-2024-0005` | The full charge went toward the deductible. | $0 |
| `SYN-2024-0007` | The plan denied the service as non-covered. | $0 |
| `SYN-2024-0012` | The pre-authorization is still pending. | Blank |

The two zero-dollar payments have different explanations. Compare their decisions, deductible amounts, and member responsibility reasons. The pending pre-authorization has no payment amount yet.

[All claim examples](../README.md) · [Claims EDI Specification](../../docs/inbound-claim-spec-structured.md)
