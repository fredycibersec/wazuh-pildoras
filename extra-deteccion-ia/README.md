# Extra: detección de ataques de IA con Wazuh 5

Material del vídeo extra del canal
[Fredy Cybersec](https://www.youtube.com/@fredyCibersec): un catálogo
técnico de 7 reglas Sigma para Wazuh 5 que detectan comportamientos de
agentes de IA ofensivos y abusos contra asistentes de IA. Es un extra de
detección, fuera de la serie de píldoras de vulnerabilidades.

El atacante ya puede ser un agente: lanza herramientas desde un CLI de
IA, sondea ficheros de credenciales y configuración MCP de asistentes,
manipula sus ajustes, apaga el logging de Bedrock o levanta modelos
locales. Estas reglas cazan esos comportamientos, no una vulnerabilidad
concreta.

## Las 7 reglas

| # | Regla | Qué caza | Nivel |
|---|-------|----------|-------|
| 01 | AI Agent CLI Starts an Attack Tool | Un CLI de agente (Claude, Codex…) lanza una herramienta de ataque (nmap, nuclei, sqlmap…) | high |
| 02 | AI Assistant Credential or MCP Configuration File Requested From a Web Server | Sondas web a `/.claude/.credentials.json`, `/.mcp.json` y rutas equivalentes | medium |
| 03 | AI Assistant or Editor Settings Written by Another Process | Otro proceso escribe los ajustes del asistente/editor (persistencia) | medium |
| 04 | Bedrock Invocation Logging or a Guardrail Removed | `DeleteGuardrail` o `DeleteModelInvocationLoggingConfiguration` en AWS | high |
| 05 | ARTEX Agentic Attack Framework User Agent in Web Logs | User-agent del framework agentic ARTEX en logs web | high |
| 06 | Local Model Server Started on an Endpoint or Server | Arranque de Ollama, vLLM, llama-server… | low |
| 07 | Decoy Canary Credential File Accessed | Acceso a un fichero señuelo de credenciales (canary) | high |

## Qué variante usar

- `reglas/sigma/` — originales sobre campos estructurados WCS. Úsalas
  cuando tu integración normaliza de verdad (Sysmon, CloudTrail, web con
  decoder): son las precisas.
- `reglas/sigma-message/` — variantes `message|contains` para fuentes de
  texto crudo (journald/syslog sin normalizar). Menos precisas, pero se
  despliegan en cinco minutos y son las que dispararon en el laboratorio.

En el laboratorio, las originales WCS **no** dispararon sobre texto de
journald: el decoder no puebla los campos estructurados (`url.path`,
`process.command_line`…) y todo queda dentro de `message`. Si tu fuente
no normaliza, usa las variantes message o escribe un decoder.

## Instalación en Wazuh 5

1. En el dashboard: Ruleset Management → Detection → Rules. Crea cada
   regla en **Draft** dentro de tu integración, pegando el YAML.
2. Promueve **Draft → Test → Custom** y deja las reglas enabled.
3. **Imprescindible:** añade las reglas nuevas al **detector** de la
   integración. Una regla en Custom no se evalúa hasta que el detector
   la incluye; en el laboratorio ese fue el paso que faltaba.
4. Prueba con eventos sintéticos antes de fiarte: un finding titulado
   por tu regla es la prueba de que dispara; un finding de la
   integración integrada solo prueba que el evento llegó.

Notas de validación de la UI (visto en Wazuh Cloud 5.0.0):

- Los tags deben ser `attack.*`; un tag propio tipo `lab-pildoras` es
  rechazado al guardar.
- `references` y `supports` van bajo `metadata`, no en la raíz.
- No puede haber dos reglas con el mismo título en el espacio: si
  conviven la original y la variante, añade un sufijo, p. ej.
  ` (message)`, al título de la variante.
- El Log test del espacio Test no tiene root decoder y no puebla el
  campo `message`, así que las variantes message no dan match ahí
  aunque sí disparen en el pipeline real. Valídalas con eventos reales
  de laboratorio.

## Resultado verificado

Probado el 2026-12-20 en una instancia real de Wazuh Cloud 5.0.0 con
eventos sintéticos: las 7 variantes message dispararon, 9 findings en
total (la 02 y la 04, dos veces cada una, una por sonda/variante). Las
reglas básicas de autenticación del mismo laboratorio generaron otros
14 findings. Nada de esto es producción: es un catálogo probado en
laboratorio, para adaptar a tu entorno.

## Falsos positivos y afinado

- Testers autorizados usando CLIs de agentes dispararán la 01 y la 06:
  acota por host, usuario o ventana de ejercicio.
- La 02 puede saltar con escáneres legítimos de superficie web; la 05
  es un indicador spoofeable, trátala como pista, no como veredicto.
- La 03 excluye a los propios editores/asistentes, pero herramientas de
  sincronización o dotfiles pueden escribir esos ficheros.
- Las variantes message buscan subcadenas en texto libre: cualquier log
  que mencione la cadena (incluida documentación o este README en un
  log) puede disparar. Afina con exclusiones de tu entorno y déjalas en
  observación antes de alertar en serio.

## Fuentes y licencia

Conceptos y parte de la lógica derivan de
[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)
(MIT). [SOCFortress Wazuh-Rules](https://github.com/socfortress/Wazuh-Rules)
(MIT) convierte el mismo upstream a reglas clásicas Wazuh 4.x; si
buscas cobertura completa en 4.x, mira ahí. La regla 07 (canary) es
original, usando la idea de señuelo del upstream. Ver
[NOTICE.md](NOTICE.md) y [LICENSE](LICENSE).
