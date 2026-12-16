# Opyn Engage Data Interoperability

This repository provides documentation and examples for exchanging data files with the Opyn Engage Platform (formerly Empara).

## Table of Contents

- [Eligibility](eligibility)
  - [Documentation](eligibility/docs)
    - [Eligibility EDI Specifications](eligibility/docs/inbound-eligibility-spec.md)
    - [Historical Member ID Supplemental File Specification](eligibility/docs/historical-member-id-spec.md)
  - [Examples](eligibility/examples)
    - [Single TPA per File](eligibility/examples/sample-inbound-eligibility-single-tpa-pn.tsv)
    - [Multiple TPAs per File](eligibility/examples/sample-inbound-eligibility-multi-tpa-pn.tsv)
    - [Single TPA per File using SSN](eligibility/examples/sample-inbound-eligibility-single-tpa-ssn.tsv)
    - [Example Historical Member ID File](eligibility/examples/sample-historical-member-ids.tsv)
- [Claims](claims)
  - [Documentation](claims/docs)
    - [Claims EDI Specifications](claims/docs/inbound-claim-spec-structured.md)
  - [Claim Examples](claims/examples/README.md)
    - [Minimal Claims and Responses](claims/examples/minimal/README.md)
    - [Workflow Status Examples](claims/examples/workflow-status/README.md)
    - [Complete Claims and Updates](claims/examples/complete/README.md)
- [Accumulators](accumulators)
  - [Documentation](accumulators/docs)
    - [Accumulator EDI Specifications](accumulators/docs/inbound-accumulator-spec.md)
  - [Examples](accumulators/examples)
    - [Example Accumulator File](accumulators/examples/sample-inbound-accumulators.tsv)
- [Reports](./report-packets/)
  - [Documentation](./report-packets/docs/)
    - [Report Packet Specification](/report-packets/docs/inbound-report-packet-spec.md)
  - [Examples](./report-packets/examples/)
    - [Example Report Packet File](/report-packets/examples/contoso_report_packets_20251120.json)

## Prerequisites

- Access to the Opyn Engage Platform requires an established Data Provider relationship. Contact your Opyn account management team for details.

## Support

- You can contact support via the [Opyn Engage Help Center](https://support.empara.io) or email at [partners@opynhealth.com](mailto:partners@opynhealth.com).
