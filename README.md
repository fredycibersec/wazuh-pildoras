# Píldoras Wazuh

Pequeñas píldoras en español, de SOC a principiantes: una amenaza reciente
y su detección paso a paso con [Wazuh](https://wazuh.com/), con las reglas
listas para copiar.

Canal de YouTube: https://www.youtube.com/@fredyCibersec

## Píldoras

| # | Vídeo | Material |
|---|-------|----------|
| 01 | NemesIIS (CVE-2026-142748): detectarlo con Wazuh | [`piloto-01-nemesiis/`](piloto-01-nemesiis/) |
| 02 | CVE-2026-105519 (IIS): el segundo agujero, detectarlo con Wazuh | [`pildora-02-cve-2026-105519/`](pildora-02-cve-2026-105519/) |
| 03 | Wazuh 5.0: novedades y migración | [`pildora-03-wazuh-5/`](pildora-03-wazuh-5/) |
| 04 | PHP bajo fuego (octubre-diciembre 2026): detección con Wazuh | [`pildora-04-php/`](pildora-04-php/) |
| 05 | Cisco ASA/FTD (CVE-2026-131524): caza con Wazuh | [`pildora-05-cisco-asa-ftd/`](pildora-05-cisco-asa-ftd/) |

## Extras

Fuera de la serie de vulnerabilidades:

| Vídeo | Material |
|-------|----------|
| Detección de ataques de IA con Wazuh 5: 7 reglas Sigma probadas en laboratorio real | [`extra-deteccion-ia/`](extra-deteccion-ia/) |
| ARTEX: detectar el ruido del atacante autónomo con Wazuh (reglas de ejemplo, no probadas en instancia real) | [`extra-artex/`](extra-artex/) |

## Cómo usar las reglas

Cada carpeta trae su fichero de reglas comentado, con dónde va en el
manager, qué necesita el agente (Sysmon, FIM…) y cómo probarlo en
laboratorio. Antes de poner una regla en producción, déjala un tiempo en
observación en tu entorno: los falsos positivos dependen de tus
aplicaciones, y cada README señala los esperables.

> La detección no sustituye al parche. Si una píldora habla de una
> vulnerabilidad explotada, lo primero es actualizar; las reglas son para
> saber si alguien ya pasó por ahí.
