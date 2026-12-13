# Piloto 01 — NemesIIS (CVE-2026-142748): detectarlo con Wazuh

Una sola petición web, sin usuario ni contraseña, y el atacante ejecuta
código en tu servidor IIS. Es NemesIIS (CVE-2026-142748, CVSS 9.8), en el
catálogo CISA KEV desde el 9 de diciembre de 2026 y explotada en campañas
reales. Afecta al ASP.NET clásico sobre .NET Framework (3.5 y 4.6.2–4.8.1);
ASP.NET Core y .NET 5 en adelante **no** están afectados.

## Lo primero: parchear

La detección no sustituye al parche. Instala la actualización de
.NET Framework de diciembre de 2026 que corresponda a tu Windows y
reinicia. Si sospechas intrusión, aísla el servidor, guarda los logs de
IIS y rota las machine keys de ASP.NET antes de volver a ponerlo en
servicio.

## Las dos detecciones

1. **El worker de IIS no lanza consolas** (`reglas-wazuh.xml`, reglas
   100600 y 100601). Con Sysmon en el servidor Windows reenviando sus
   eventos al agente, alerta de nivel 12 si `w3wp.exe` lanza `cmd`,
   PowerShell, `vbc.exe` u otro intérprete; la 100601 (nivel 8) inventaría
   cualquier proceso hijo para afinar la lista blanca por pool.
2. **Ficheros web nuevos en inetpub** (reglas 100602 y 100603). Con el FIM
   de Wazuh vigilando `C:\inetpub\wwwroot` en tiempo real, un `.aspx` nuevo
   fuera de un despliegue alerta a nivel 12, y si el contenido trae
   primitivas típicas de webshell, a nivel 15.

## Instalación y prueba

Todo está comentado en la cabecera de [`reglas-wazuh.xml`](reglas-wazuh.xml):
dónde va en el manager (`/var/ossec/etc/rules/nemesiis_rules.xml`), qué
bloques necesita el `ossec.conf` del agente (canal de Sysmon y `syscheck`
realtime) y la prueba rápida en laboratorio. Nunca pruebes contra
producción.

Ojo con los falsos positivos: aplicaciones antiguas y tareas de
Exchange/SharePoint a veces lanzan procesos legítimos desde el worker, y
la compilación en caliente de ASP.NET genera `csc.exe`/`vbc.exe` tras un
despliegue. Deja las reglas una semana en observación y haz lista blanca
por pool de aplicaciones (`win.eventdata.parentUser`, p. ej.
`IIS APPPOOL\<nombre>`) antes de escalarlas a incidente.

## Fuentes

- CISA KEV: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- Análisis de NemesIIS: https://blog.ostorlab.co/es/nemesiis-aspnet-pre-auth-rce-cve-2026-142748.html
- Detección de webshells con Wazuh (base de estas reglas): https://wazuh.com/blog/web-shell-attack-detection-with-wazuh/
