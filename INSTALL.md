# Corelight ECS ingest installation guide

Use the bundled `ecs-templates/corelight_ecs.py` installer and select `ingest`.
The installer uses the sibling `ecs-mapping` directory as its default source.
Review the [pack installation and preflight](../README.md) before first export.

For upgrades, capture the deployed ingest and template definitions, run a dry
run, and review changes against local customizations. After deploying, confirm
the sensor Elastic Exporter invokes `corelight-ecs-main-pipeline` and verify the
expected ECS fields and destination streams with representative Corelight events.

See the [Suricata](../SURICATA_CORELIGHT_MAPPING.md),
[Anomaly Detection](../ANOMALY_DETECTION_MAPPING.md), and
[YARA](../YARA_CORELIGHT_MAPPING.md) mapping guides for dataset-specific checks.
