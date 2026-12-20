# Attribution

- Detection concepts, framework coverage and several rule logics are derived
  from ThreatDefence/agentic-attack-detections (MIT License, Copyright (c) 2026
  ThreatDefence Pty Ltd and contributors):
  https://github.com/ThreatDefence/agentic-attack-detections
- The classic-XML approach is informed by socfortress/Wazuh-Rules, folder
  "Agentic AI Attacks" (MIT), which converts the same upstream into Wazuh 4.x
  rules: https://github.com/socfortress/Wazuh-Rules
- Rules in sigma/ and wazuh-xml/ here are rewritten for this prototype, not
  copied verbatim; rule 07 (canary) is original, using the upstream decoy idea.
- Only referenced, not included: upstream Suricata/YARA/KQL/STIX content and
  the 678 generated SOCFortress XML rules.
