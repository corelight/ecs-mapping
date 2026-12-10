# Modification notice

This directory contains BSD-3-Clause-licensed content from
[`corelight/ecs-mapping`](https://github.com/corelight/ecs-mapping).
The upstream baseline is commit `7638199`. The original Corelight
license and copyright notices remain with the source.

The pack includes these local Corelight changes.

1. Replaced the earlier anomaly transformation with the official exported
   `anomaly.log` contract, including `use_case`, item/baseline fields, arrays,
   scores, ignorable state, and all `nn1` through `nn10` neighbor fields. Added
   the official `first_seen.log` parser and routed both datasets to the
   dedicated `anomaly_detection` stream. Sensor-internal `corelight_ad_*` logs
   are explicitly outside the exporter pipeline scope.
2. Added direct-ingest normalization for Corelight cloud/AWS VPC connection
   fields consumed by strict dashboard and ES|QL queries.
3. Added final lowercase normalization for `network.protocol`, matching the
    existing Logstash path and preventing upper/lowercase aggregation splits.
4. Added sanitized asset-classification, official anomaly, and
    first-seen fixtures, automated contract/parity tests, and installation
    guidance.
5. Completed the direct-ingest mapping for all documented
    `suricata_corelight` fields. Corrected alert-action expansion, retained
    numeric source types during ECS projection, preserved raw rule/reference/
    XFF values, and added explicit VLAN, ICMP, packet, payload, and printable-
    payload handling aligned with the Logstash path.
6. Documented the validated Suricata deployment lifecycle: clean deployments
    install templates and pipelines before first export and require no manual
    mapping or rollover. Older streams receive updated assets first and a
    reviewed rollover only when their backing index predates the explicit
    payload mappings. The runbook now names all four sensor-side payload
    controls and requires a newly generated alert for validation.
7. Added dedicated direct-ingest pipelines for `yara_corelight` match records
    and `yara_error_corelight` scanner failures. The match pipeline maps the
    complete documented file, hash, rule, namespace, tag, metadata, endpoint,
    UID, and FUID contract; the error pipeline records failed inspection
    separately and never treats an error as a clean or matched verdict.
8. Strengthened the official `asset_classification` contract test from a
    representative subset to all 16 documented fields and verified its direct
    ingest projections match the Logstash path. Reconfirmed that
    `suricata_corelight` retains packet, payload, and printable-payload evidence
    and documented the UID pivot to `conn.spcap_url` for Smart PCAP retrieval.
