# Píldora 04 — PHP bajo fuego: detección con Wazuh

Reglas defensivas para vigilar intentos de explotación de los fallos PHP de
octubre-diciembre de 2026 (PHP2Shell CVE-2026-109618/109619, CVE-2026-115560,
CVE-2026-129289 y la tanda del 17-12-2026) y señales genéricas de compromiso
web. La detección no sustituye al parche: actualiza a PHP 8.2.37, 8.3.38,
8.4.29, 8.5.14 o 8.6.1, según tu rama, y reinicia PHP. Esa tanda corrige
15 CVE; los de mayor impacto exigen montajes concretos (mod_php, JIT
activado, charset heredado o conexión MySQL gb18030) y PHP no confirma
explotación en la calle de esa tanda.

## Qué detecta

- `100620` (nivel 12): progreso de subida de sesión en logs web/WAF
  (puerta de CVE-2026-115560). Solo dispara si tu log registra ese campo;
  viaja en el cuerpo multipart, no en la URL.
- `100621` (nivel 10): acceso a `phpinfo` o scripts de prueba.
- `100622` (nivel 13): URI típica de webshell (`shell.php`, `cmd.php`...).
- `100623` (nivel 13): FIM, fichero `.php` nuevo o modificado en el webroot.
- `100624` (nivel 14): proceso web lanzando shell/descarga (auditd execve).
- `100625` (nivel 10): crash de worker PHP-FPM.
- `100626` (nivel 11): ráfaga de sondeos desde la misma IP.

## Instalación

1. Copia `reglas-wazuh.xml` en el manager como
   `/var/ossec/etc/rules/php_2026_rules.xml` (o pega el contenido en
   `local_rules.xml`).
2. En el agente del servidor web: logs de acceso y de error llegando a
   Wazuh, FIM en tiempo real sobre el webroot
   (`<directories realtime="yes" check_all="yes">/var/www/html</directories>`,
   ajusta la ruta) y auditd con regla `execve` para el usuario web
   reenviando `/var/log/audit/audit.log`.
3. Reinicia el manager: `systemctl restart wazuh-manager`.

## Pruebas y falsos positivos

Valida cada regla con `wazuh-logtest` pegando líneas reales de tus logs
antes de fiarte: el decodificador web debe poblar `url` e `id`, y el formato
de tus eventos auditd puede diferir. Despliegues legítimos tocan `.php` en
el webroot y algunas apps llaman a `curl`/`wget` desde PHP: deja las reglas
una semana en observación, crea lista blanca por ventana de despliegue y
ajusta niveles a tu entorno.

## Fuentes

php.net y avisos de seguridad de php-src (release del 17-12-2026), CISA KEV
(PHP2Shell, 26-10-2026), NVD (CVE-2026-115560, CVE-2026-129289).

Vídeo de la píldora en el canal de YouTube @fredyCibersec:
https://www.youtube.com/@fredyCibersec
