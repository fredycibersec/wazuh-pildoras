# Extra ARTEX — detección defensiva en Wazuh

Reglas de ejemplo del extra de actualidad de Fredy Cybersec (@fredyCibersec):
detectar el ruido de un atacante autónomo tipo ARTEX antes de que encadene
credenciales, API y nube.

> **Estado de validación:** reglas validadas sintácticamente según la
> documentación oficial de Wazuh (sintaxis XML del ruleset:
> `frequency`/`timeframe` + `if_matched_sid`/`if_matched_group` +
> `same_source_ip`, categoría `web-log`, campo `id` como código de estado y
> `url` en decodificadores web) y contra eventos sintéticos.
> **No probadas en una instancia Wazuh real.** Pruébalas en tu laboratorio
> (p. ej. con `wazuh-logtest`) y ajusta umbrales y campos a tus
> decodificadores antes de llevarlas a producción.

## Reglas (`reglas-artex.xml`, IDs 100650–100657)

| ID | Detección | Nivel |
|---|---|---|
| 100650 | Respuesta web de error 401/403/404 (base de contexto) | 3 |
| 100651 | 50 errores web en 5 min desde la misma fuente | 10 |
| 100652 | Firma de ataque web (inyección, travesía, ficheros sensibles) | 6 |
| 100653 | 10 firmas en 5 min desde la misma fuente | 12 |
| 100654 | 20 fallos de autenticación en 5 min desde la misma fuente | 10 |
| 100655 | Acceso correcto tras ráfaga de fallos, misma fuente | 13 |
| 100656 | Cambio en identidad de aplicación / OAuth (credenciales, consentimientos) | 12 |
| 100657 | Posible consola o user-agent ARTEX en logs (pista, no veredicto) | 8 |

## Instalación

Copia `reglas-artex.xml` a tu fichero de reglas locales del manager
(p. ej. `/var/ossec/etc/rules/local_rules.xml` o un fichero propio en
`/var/ossec/etc/rules/`), revisa que los IDs no colisionan con tus reglas y
reinicia el manager. En Wazuh 5, traslada la lógica a Sigma según tu
integración y verifica la cadena completa hasta el finding.

## Ajuste y falsos positivos

- Escáneres legítimos y pruebas de pentesting autorizadas dispararán
  100651/100653: excluye tus fuentes conocidas.
- La regla 100656 usa texto típico de auditoría de Entra ID; adapta el
  `match` a tu IdP/nube.
- La 100657 es falsificable: úsala para corroborar e inventariar, no como
  veredicto. Busca también consolas ARTEX expuestas en tu perímetro
  (el FBI citó >1.600 consolas expuestas a principios de noviembre de 2026,
  según investigadores).

## Mitigaciones asociadas

MFA en sistemas críticos, rotación inmediata de secretos expuestos, revisión
de aplicaciones de terceros y sus permisos, parcheo de lo expuesto en un día
o menos, inventario de superficie externa (incluidos proveedores y
aplicaciones olvidadas) y señuelos bien vigilados.

## Fuentes

- FBI FLASH-20261113-001 (13/11/2026): https://www.ic3.gov/CSA/2026/261113.pdf
- CERT-EU (5/11/2026): https://cert.europa.eu/blog/from-penetration-testing-to-cyber-threat-beware-of-artex
- CERT-EU (dic 2026): https://cert.europa.eu/blog/close-the-doors-before-the-break
- Documentación Wazuh, sintaxis de reglas: https://documentation.wazuh.com/

Enfoque defensivo y educativo. Sin instrucciones para desplegar o usar ARTEX.
