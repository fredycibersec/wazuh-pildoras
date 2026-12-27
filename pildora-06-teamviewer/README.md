# Píldora 06 — TeamViewer CVE-2026-125690: detectar con Wazuh

Cadena de ejecución remota de código sin autenticación y sin interacción
(CVSS 10.0) en clientes TeamViewer Remote, Tensor y ONE. Boletín
TV-2026-1017, 2026-12-07. Escritorio corregido en **15.84.7**; las ramas
antiguas y el móvil tienen sus propias versiones corregidas (ver boletín).
Sin explotación confirmada ni entrada en CISA KEV a 2026-12-23
(PoC públicos no confirmados; boletín sin cambios desde 2026-12-15).

La protección en servidor (un dispositivo vulnerable solo acepta socios
que ya habían conectado) **no sustituye al parche**: la exposición en LAN
permanece. Si no puedes actualizar, detén aplicación y servicio hasta hacerlo.

## Reglas (`reglas-wazuh.xml`, IDs 100660-100667)

Sin indicadores publicados, estas reglas no firman el exploit: cazan
inventario y comportamiento.

| ID | Qué caza | Nivel |
|---|---|---|
| 100660 | Evento TeamViewer (base) | 10 |
| 100661 | TeamViewer lanza shell/intérprete | 13 |
| 100662 | TeamViewer lanza binario/script inusual | 12 |
| 100663 | Servicio nuevo tras sesión (persistencia) | 12 |
| 100664 | Ejecutable creado/recibido en sesión | 11 |
| 100665 | Conexión entrante a verificar | 11 |
| 100666 | Socio nuevo/desconocido | 14 |
| 100667 | Ráfaga de conexiones (3/10 min, mismo agente) | 12 |

## Instalación y requisitos

1. Copia `reglas-wazuh.xml` a `/var/ossec/etc/rules/teamviewer_2026_rules.xml`
   en el manager y reinicia: `systemctl restart wazuh-manager`.
2. Inventario de versiones: Syscollector en los agentes
   (`<wodle name="syscollector">` con paquetes) y búsqueda de TeamViewer
   por debajo de la versión corregida de su rama.
3. Proceso padre/hijo: telemetría tipo Sysmon (Windows) o auditd/eBPF
   (Linux) integrada en Wazuh. Sin ella, 100661/100662 no tienen señal.
4. Valida con `wazuh-logtest` y eventos sintéticos en laboratorio antes
   de producción; ajusta el orden de campos a tu fuente real.

## Falsos positivos

Técnicos legítimos lanzando consola, instalando software o creando
servicios en sesión. Correlaciona con horario, usuario, socio y origen;
deja las reglas una semana en observación y ajusta listas blancas.

## Fuentes

- TeamViewer, boletín TV-2026-1017 (2026-12-07).
- Registro CVE-2026-125690 (CVSS 3.1 10.0, AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H).
- CISA KEV consultado a 2026-12-23: sin entrada.

Vídeo: Píldoras Wazuh, canal @fredyCibersec (Fredy Cybersec).
