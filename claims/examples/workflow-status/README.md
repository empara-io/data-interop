# Workflow status examples

The February 29 files show 17 independent claims. Each request has one $150 charge, making it easy to compare how the responses describe different stages of processing. The codes illustrate one provider's workflow. Your own codes and descriptions may differ.

- [Claim requests](contoso_claim_requests_20240229.tsv) contain the original charges.
- [Claim responses](contoso_claim_responses_20240229.tsv) show the status, outcome, decision, and any payment for each claim.
- [Workflow status reference](workflow-status-reference.tsv) lists the example codes, display names, descriptions, outcomes, and decisions for comparison. This table is for reference only.

## Compare the responses

Search for a code at the end of a claim ID. For example, `SYN-WFS-HOLD` shows a claim awaiting information.

| Compare | What to look for |
| --- | --- |
| `AUDT` and `HOLD` | Both decisions are pending. The descriptions explain which claim is under review and which needs more information. |
| `DUPL` and `DUPO` | One possible duplicate is under review. The other claim has been closed as a duplicate. |
| `COMP`, `VOUC`, and `PAID` | All three are approved. Payment is being finalized, scheduled, or issued, respectively. Only `PAID` shows a $150 payment in this group. |
| `VOID` and `ERR` | The first describes a canceled payment and the second a canceled claim. Both records remain active in these files. |

To follow the same claim across two days, see the [complete examples](../complete/README.md). Claim `CTS-24-00013` moves from `COMP` to `PAID`, while `CTS-24-00012` shows how a provider withdraws a record sent in error.

[All claim examples](../README.md) · [Workflow status in the Claims EDI Specification](../../docs/inbound-claim-spec-structured.md#workflow-status)
