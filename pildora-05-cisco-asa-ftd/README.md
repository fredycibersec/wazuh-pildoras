# Píldora 05 — Cisco ASA/FTD CVE-2026-131524: caza con Wazuh

RCE sin autenticar como root en el servidor web VPN de Cisco Secure
Firewall ASA y FTD (heap overflow, CWE-122, CVSS 3.1 10.0), explotado
desde noviembre de 2026. Aviso Cisco y entrada en CISA KEV el
16-12-2026, plazo federal 19-12-2026.

La corrección de septiembre de 2026 (hardening) cubre este CVE pero no
los otros cuatro fallos SSL VPN de diciembre (CVE-2026-131525/26/27/29).
Actualiza a la versión de diciembre de 2026, que corrige los cinco.
Sin workaround. Expuesto solo si publicas VPN (webvpn activado o IKEv2
con client-services). FMC no afectado.

## Detecciones (reglas 100630-100637)

Caza post-explotación sobre syslog ASA (Cisco no ha publicado IoC y el
exploit puede no dejar log):

| ID | Qué caza | Nivel |
|---|---|---|
| 100630 | Cambio de configuración (111010) | 12 |
| 100631 | Comando sensible cuentas/AAA/logging/VPN | 14 |
| 100632 | Usuario local añadido o privilegio cambiado (502101/502103) | 14 |
| 100633 | Logging desactivado o reducido | 13 |
| 100634 | Rechazo de autenticación WebVPN (716039) | 8 |
| 100635 | Ráfaga de rechazos VPN desde la misma IP | 12 |
| 100636 | Rechazo AAA (113005) | 8 |
| 100637 | Reinicio/caída inesperada | 12 |

## Instalación

1. Syslog del ASA/FTD al manager Wazuh (remote syslog, puerto 514) con
   `logging trap informational` en el equipo.
2. Copia `reglas-wazuh.xml` a `/var/ossec/etc/rules/cisco_asa_2026_rules.xml`.
3. Reinicia: `systemctl restart wazuh-manager`.

## Prueba

Valida con `wazuh-logtest` pegando líneas reales de tu equipo, p. ej.:

```
%ASA-5-111010: User admin, running ASDM from 10.0.0.5, executed "username soporte privilege 15"
%ASA-6-716039: Group <VPN> User <invitado> IP <203.0.113.9> Authentication rejected
```

## Falsos positivos

Cambios legítimos fuera de ventana, altas de usuarios de soporte y
contraseñas VPN olvidadas. Ajusta listas blancas (cuentas e IPs de
gestión, ventanas de cambio) y deja las reglas una semana en
observación antes de subir niveles.

## Fuentes

- Cisco: cisco-sa-asaftd-vpn-rce-r4rHZ4QV y
  cisco-sa-asaftd-authbypass-h79qD82x (16-12-2026)
- CISA KEV: CVE-2026-131524 (16-12-2026, plazo 19-12-2026)
