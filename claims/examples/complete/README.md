# Complete claims and updates

These files show two days of activity for a fictional provider. Start with March 11 to explore detailed billing and payment scenarios. Then compare March 12 with March 11 to see what changed for three claims.

| Date | Claim requests | Claim responses |
| --- | --- | --- |
| March 11 | [13 claims with 24 service lines](contoso_claim_requests_20240311.tsv) | [13 matching responses](contoso_claim_responses_20240311.tsv) |
| March 12 | [One withdrawn request](contoso_claim_requests_20240312.tsv) | [Three updated responses](contoso_claim_responses_20240312.tsv) |

## Follow a claim across both days

Filter both response files by `claimId`. Each updated response keeps its original `claimResponseId`. Only the withdrawn claim also appears in the March 12 request file.

| Claim ID | March 11 | March 12 |
| --- | --- | --- |
| `CTS-24-00011` | The pre-authorization is on hold pending more information. | The plan approves the pre-authorization with an estimated $520 benefit. No payment has been issued. |
| `CTS-24-00012` | The response shows an $80 payment. | The provider withdraws both the request and response. Look for `entered-in-error` in both files, even though the response still shows the original payment. |
| `CTS-24-00013` | The plan approves an $80 benefit and is finalizing payment (`COMP`). | The response shows `PAID` and includes the $80 payment, its date, and its identifier. |

## Explore the March 11 scenarios

| Claim ID | What to compare in the request and response |
| --- | --- |
| `CTS-24-00001` | Follow an office visit, injection, and medication across three lines. Compare the copay collected at the visit with the coinsurance on the other lines. |
| `CTS-24-00002` | Add the four benefit amounts for an outpatient procedure. A $25 adjustment for a prior overpayment reduces the $880 benefit to an $855 payment. |
| `CTS-24-00003` through `CTS-24-00005` | Compare three pharmacy claims with a fixed copay, percentage-based coinsurance, and no member cost, respectively. |
| `CTS-24-00006` | See how the primary plan's contribution and the secondary plan's benefit appear on each dental service line. |
| `CTS-24-00007` | Find the discount and sales tax on the eyeglass frames. The cost exceeds the frame allowance, leaving part of the charge to the member. |
| `CTS-24-00008` | Trace the member's share of out-of-network physical therapy charges and see who receives the payment. |
| `CTS-24-00009` | Compare the approved first line with the denied second line to see why the overall decision is partial. |
| `CTS-24-00010` | Compare the missing rendering provider identifier with the processing error in the response. Unlike the denial above, this response has no decision. |

[All claim examples](../README.md) · [Claims EDI Specification](../../docs/inbound-claim-spec-structured.md)
