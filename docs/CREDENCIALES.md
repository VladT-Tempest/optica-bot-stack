# Inventario de credenciales — Óptica Dra. Milena Hurtado

> **Este archivo es el MAPA, no la caja fuerte.**
> Aquí se documenta *qué* credenciales existen, *para qué* sirven y *dónde* se usan.
> **Nunca** se escriben aquí contraseñas, tokens, API keys, hashes, usuarios de acceso,
> nombres de buckets ni IDs de cuenta (el repo es público).
> El valor de cada secreto vive en el gestor de contraseñas, en la entrada indicada en la columna "Entrada en el gestor".

Última revisión: 04/12/2026 (secreto del latido del backup, HAL-15; antes, 03/12/2026: llave de lectura de telemetría para el CRM, tarea 83; antes, cierre de la tarea 67: llave amplia de Zernio revocada, credenciales de Dualhook y Zernio sandbox borradas de n8n) · Leyenda: ✅ confirmado · ❓ por completar · ⛔ revocada / fuera de uso

---

## Convención (XYborg)

**Nombre de la entrada en el gestor:** `CLIENTE · SERVICIO · PARA QUÉ`
Ejemplo: `OPTICA · Caddy basic auth · Candado del editor n8n`

**Carpeta en el gestor:** una por cliente (`OPTICA`, `XYBORG-INTERNO`, `PERSONAL`, …)

**Nota obligatoria en cada entrada (3 líneas):**
1. *Qué protege / para qué sirve*
2. *Dónde vive* (archivo, variable de entorno, credencial de n8n, consola)
3. *Creada: fecha · Cómo rotarla*

**Al crear o rotar un secreto:** actualizar la entrada del gestor **y** la fila de este archivo (fecha de última revisión).

---

## 1. Servidor (AWS EC2 + Docker Compose)

El archivo `.env` del stack concentra los secretos del servidor. Nunca va al repo
(`.gitignore`), tiene permisos `600` (solo su dueño lo lee) y viaja dentro de
`stack.tar.gz` en el backup diario. La plantilla sin valores es `.env.example`.

| Credencial | Para qué sirve | Dónde vive el secreto | Entrada en el gestor | Estado |
|---|---|---|---|---|
| Cuenta root de AWS | Solo emergencias (facturación, recuperación). No se usa en el día a día | Correo administrativo del dominio XYborg (inicio de sesión con Google) | `XYBORG-INTERNO · AWS root · Emergencias` | ✅ |
| Usuario IAM de administración | Uso diario de la consola AWS. Sin access keys | Consola AWS | `XYBORG-INTERNO · AWS IAM · Consola diaria` | ✅ |
| Acceso a la EC2 | Shell en el servidor vía SSM Session Manager (sin SSH) con `conectar.sh` | Hereda del usuario IAM | — (no tiene secreto propio) | ✅ |
| Caddy basic auth | Candado delante del editor de n8n en ambos dominios. Quedan públicos: `/webhook/*`, `/mcp-server/*`, `/rest/push*`, `/healthz`, `/rest/telemetry/*` y, desde el 20/11/2026, el OAuth del conector MCP, que la nube del cliente llama sin navegador: `/.well-known/oauth-authorization-server*`, `/.well-known/oauth-protected-resource*`, `/mcp-oauth/register`, `/mcp-oauth/token`, `/mcp-oauth/revoke`. `/mcp-oauth/authorize` sigue con candado. **No cerrar esas rutas: tumban el conector MCP de n8n** | `.env` → `N8N_EDITOR_USER` / `N8N_EDITOR_HASH` (cada `$` del hash bcrypt va duplicado: `$$`) | `OPTICA · Caddy basic auth · Candado del editor n8n` | ✅ creada 22/10/2026; en Bitwarden (carpeta `OPTICA`) desde el 23/11/2026 |
| Cuenta propietaria de n8n | Login del editor de n8n | Base de datos de n8n | `OPTICA · n8n · Cuenta dueño del editor` | ✅ en Bitwarden (carpeta `OPTICA`) desde el 23/11/2026. Usuario = correo; no confundir con el candado de Caddy (usuario sin correo, mismo sitio) |
| Clave de cifrado de n8n | Cifra las credenciales guardadas en n8n. **Si se pierde, todas las credenciales de n8n quedan ilegibles. No rotar a la ligera** (obliga a recrear todas las credenciales) | `.env` (`N8N_ENCRYPTION_KEY`), coincide con `/home/node/.n8n/config` en el volumen de n8n. Copia fuera de AWS en el gestor | `OPTICA · n8n · Encryption key` | ✅ respaldada 22/10/2026 |
| Contraseña de Postgres | Base de datos de Owly (pgvector) | `.env` (`POSTGRES_PASSWORD`) | `OPTICA · Postgres · Base de Owly` | ❓ |
| Respaldos diarios a S3 | `/etc/cron.d/optica-backup` → `/usr/local/bin/backup-optica.sh` a las 02:00 Bogotá (07:00 UTC); log en `/var/log/backup-optica.log`. Bucket privado, cifrado, con versionado y ciclo de vida | Sin access keys: usa el rol IAM de la instancia. El nombre del bucket vive en `.env` (`BACKUP_BUCKET`) desde el 26/10/2026 | — (no tiene secreto propio) | ✅ probado 26/10/2026 |
| Latido del backup | Webhook de n8n que avisa al watchdog que el backup corrió. **Desde el 04/12/2026 exige el header `X-Heartbeat-Token`** (sin él responde 403), para que nadie pueda mandar latidos falsos (HAL-15) | `.env`: `BACKUP_HEARTBEAT_URL` (la URL, no publicarla) y `BACKUP_HEARTBEAT_TOKEN` (el secreto). El script lo envía por stdin para que no aparezca en `ps`. Para rotarlo: cambiarlo a la vez en el `.env` y en la credencial de n8n `OPTICA · Backup · Token del latido` | `OPTICA · Backup · Token del latido` | ✅ probado 04/12/2026 (sin secreto: 403; backup real: latido registrado) |
| API de n8n / MCP | Conector MCP de n8n usado por Claude | Configuración de n8n (token MCP) | `OPTICA · n8n MCP · Conector Claude` | ❓ |

## 2. Credenciales guardadas en n8n

| Nombre en n8n | Tipo | Para qué sirve | Origen del secreto | Entrada en el gestor | Estado |
|---|---|---|---|---|---|
| WhatsApp account | WhatsApp API | Owly envía mensajes (Cloud API) | Token **permanente** del usuario del sistema `bot-optica` (Meta Business) | `OPTICA · Meta bot-optica · Token WhatsApp Owly` | ✅ |
| WhatsApp OAuth account | WhatsApp Trigger | Trigger de WhatsApp | App `optica-faq-bot` (App ID / App Secret) | `OPTICA · Meta app optica-faq-bot · App secret` | ❓ confirmar si se usa |
| Meta Graph API - bot-opticasocial | Facebook Graph API | Publicación automática en Facebook e Instagram | Token del usuario del sistema `bot-opticasocial` | `OPTICA · Meta bot-opticasocial · Token publicación` | ✅ |
| DualHook Outbound | Header Auth | Salida hacia Dualhook (bot viejo `optica-faq-bot` y despedida de `optica-cierre-inactividad`) | Llave `dh_live_` del panel de Dualhook | `OPTICA · Dualhook · Header outbound` (marcada «[CANCELADA 26/11/2026]») | ⛔ llave revocada el 26/11/2026 al desconectar Dualhook; **credencial borrada de n8n el 03/12/2026**, tras eliminar «Enviar despedida» y despublicar `optica-faq-bot` |
| Zernio API (óptica) | Header Auth | **Producción:** los 3 nodos de envío de `optica-faq-bot-zernio` (Owly → pacientes) | API key `owly-n8n-optica` de Zernio, **restringida al perfil de la óptica y al permiso Messages** | `OPTICA · Zernio · API key de Owly (solo perfil óptica)` | ✅ en uso desde el 26/11/2026 |
| Zernio API | Header Auth | Llave amplia usada durante las pruebas en sandbox | API key `owly-n8n` de Zernio (toda la cuenta) | `[REVOCADA 03/12/2026] OPTICA · Zernio · API key de Owly (todos los perfiles, sandbox)` | ⛔ llave revocada en Zernio el 03/12/2026 (último uso 25/11); **credencial borrada de n8n el mismo día** |
| OPTICA · Telemetría CRM · Llave de lectura de métricas | Header Auth (`X-API-Key`) | Protege el webhook GET `/webhook/telemetria/v1/diaria` del workflow `optica-telemetria-get`, por donde el CRM de XYborg lee los agregados diarios de Owly (`owly_metricas_diarias`, sin datos personales). Solo lectura | Llave generada por Vladt, **exclusiva para esto** (contrato de telemetría v1 del CRM): no es la de WhatsApp, ni la de n8n, ni se reutiliza en otro lado. El CRM la lee desde su `.env` del laboratorio (solo el nombre de la variable vive en el CRM) | `OPTICA · Telemetría CRM · Llave de lectura de métricas` (carpeta `OPTICA`) | ✅ creada el 03/12/2026 (tarea 83); probada desde fuera: con la llave 200, llave falsa o sin llave 403. **Cómo rotar:** nueva llave en el gestor → cambiarla en la credencial de n8n y en el `.env` del CRM a la vez → probar el GET → borrar la vieja del gestor |
| OPTICA · Backup · Token del latido | Header Auth (`X-Heartbeat-Token`) | Protege el webhook `Latido Backup` de `optica-backup-watchdog`: solo el script de backup de la EC2 puede registrar el latido | Secreto aleatorio de 32 bytes generado en la EC2 (`openssl rand -hex 32`); el mismo valor vive en el `.env` como `BACKUP_HEARTBEAT_TOKEN`. Nunca pasó por Claude | `OPTICA · Backup · Token del latido` | ✅ en uso desde el 04/12/2026 |
| Anthropic account | Anthropic API | Owly (Haiku) y generación de copy | Consola de Anthropic | `XYBORG-INTERNO · Anthropic · API key óptica` | ❓ |
| Google Gemini - optica-imagenes | Gemini API | Generación de imágenes (Nano Banana) | Google AI Studio / Cloud | `OPTICA · Gemini · Imágenes` | ❓ |
| AWS S3 - optica-social-media | AWS | Subir imágenes públicas para Instagram. La usa solo el nodo «Subir imagen a S3 (publica)» del workflow `optica-generador-imagenes` | Access key del usuario IAM dedicado `n8n-optica-social-images` (solo S3, solo el bucket de imágenes de redes). Llave activa terminada en `7CLJ` | `OPTICA · AWS S3 · Llave de n8n para subir imágenes de redes` (carpeta `OPTICA`) | ✅ rotada 30/11/2026 (P-65): la anterior (terminada en `PQWL`, creada 01/09/2026) fue borrada. Próxima rotación ~28/02/2027 (90 días), salvo que antes la tarea 80 elimine la llave pasando a un rol de AWS («AWS (Assume Role)» en n8n). **Cómo rotar:** crear 2.ª llave → guardarla en el gestor (ID y secreto) → cambiarla en n8n → probar con una subida REAL a S3 (el «Test connection» de n8n solo valida con STS, no prueba permisos de S3) → desactivar la vieja → repetir la prueba → confirmar en IAM (*Last used*) → borrar la vieja |
| Postgres account | Postgres | Memoria y registros de Owly | Misma contraseña que `.env` | ver sección 1 | ✅ |
| Telegram account | Telegram API | Avisos a la óptica, revisión de borradores y alertas | Token del bot (BotFather) | `OPTICA · Telegram · Bot avisos` | ❓ confirmar nombre del bot |
| Notion account | Notion API | Banco de Contenido | Integración interna de Notion | `OPTICA · Notion · Integración Banco de Contenido` | ❓ |

## 3. Meta Business (portafolio "Óptica Dra. Milena Hurtado")

| Activo | Para qué sirve | Acceso | Notas | Estado |
|---|---|---|---|---|
| Usuario del sistema `bot-optica` | Token de Owly (WhatsApp Cloud API) | Admin (se podría bajar a Employee) | Activos: app `optica-faq-bot`, WhatsApp account del número de la óptica | ✅ |
| Usuario del sistema `bot-opticasocial` | Token de publicación en redes | Employee | Activos: página de Facebook, app `optica-social-publisher`, Instagram (Contenido y Estadísticas) | ✅ |
| Messaging account "PRUEBAS – Owly (número de test +1 555)" | **Solo pruebas** (número de test de Meta), no recibe pacientes | — | Antes se llamaba "Mensajería Owly – Producción" por error; renombrada el 23/11/2026. Sin método de pago | ✅ |
| Messaging account "Óptica Dra Milena Hurtado" | **La real de pacientes:** número de la óptica en coexistencia (app de WhatsApp Business en el celular + Cloud API para Owly) | — | Con método de pago. **Desde el 26/11/2026 conectada a Zernio** (Embedded Signup con coexistencia, sin compartir historial). Dualhook ya no es socio del portafolio | ✅ |
| Administrador del portafolio | Gestión de Meta Business | ❓ cuentas personales con rol admin | Documentar quién es admin además de Vladt | ❓ |

## 4. Sitio web y presencia

| Credencial | Para qué sirve | Dónde | Entrada en el gestor | Estado |
|---|---|---|---|---|
| Panel del hosting | SSL y archivos del sitio (hosting gratuito incluido en el plan de internet Claro de la óptica) | ❓ | `OPTICA · Hosting Claro · Panel` | ❓ **pendiente ubicar** |
| WordPress (`/wp-admin`) | Editar contenido del sitio | `opticamilenahurtado.com/wp-admin` | `OPTICA · WordPress · Admin sitio` | ❓ **pendiente ubicar** |
| DNS / registrador del dominio | Registros DNS de `opticamilenahurtado.com` | ❓ | `OPTICA · Dominio · DNS` | ❓ |
| DNS de `xyborgautomation.com` | Registro de `bot.xyborgautomation.com` | ❓ | `XYBORG-INTERNO · Dominio · DNS` | ❓ |
| Google Business | Horario oficial y ficha de la óptica | Google | ❓ | ❓ |
| Monitor externo del healthcheck | Vigila el healthcheck del bot | ❓ | ❓ | ❓ |
| GitHub `optica-bot-stack` | Código del stack | GitHub | `XYBORG-INTERNO · GitHub · Cuenta` | ✅ |

## 5. Proveedores de mensajería (WhatsApp)

| Credencial | Para qué sirve | Dónde vive el secreto | Entrada en el gestor | Estado |
|---|---|---|---|---|
| Cuenta de Zernio | Plataforma de la API de WhatsApp de Owly **desde el 26/11/2026** (reemplazó a Dualhook, tarea 67). La cuenta es de XYborg; la óptica es un perfil dentro de ella. *Zero content retention* activado para todo el equipo | Panel de Zernio (login con el correo administrativo del dominio XYborg) | `XYBORG-INTERNO · Zernio · Cuenta de la plataforma de mensajería` | ✅ |
| API key `owly-n8n-optica` | Envíos de Owly. Restringida al perfil de la óptica y al permiso Messages | Panel de Zernio → credencial de n8n `Zernio API (óptica)` | `OPTICA · Zernio · API key de Owly (solo perfil óptica)` | ✅ en producción |
| API key `owly-n8n` | Llave amplia (toda la cuenta) de las pruebas en sandbox | Panel de Zernio (la credencial de n8n `Zernio API` ya no existe) | `[REVOCADA 03/12/2026] OPTICA · Zernio · API key de Owly (todos los perfiles, sandbox)`: guarda solo una referencia, no la llave | ⛔ revocada el 03/12/2026 |
| Secreto del webhook de Zernio | Firma HMAC (`X-Zernio-Signature`) de los eventos que llegan a `optica-faq-bot-zernio`. El workflow la valida **dentro de Postgres**: el secreto nunca pasa por n8n | Postgres, tabla `xyborg_secretos` (`nombre = 'zernio_webhook'`); el mismo valor en el webhook `owly-produccion` del panel de Zernio | `OPTICA · Zernio · Secreto del webhook` | ✅ |
| Cuenta de Dualhook | Proveedor anterior de la API de WhatsApp | Panel de Dualhook | `OPTICA · Dualhook · Cuenta` | ⛔ desconectada el 26/11/2026; **plan cancelado** antes del cobro del 06/12/2026 |

---

## Pendientes de este inventario

- [ ] Completar los ❓
- [x] Respaldar `N8N_ENCRYPTION_KEY` fuera del servidor (22/10/2026)
- [ ] Revisar si `bot-optica` puede bajar de Admin a Employee
- [x] Revisar permisos mínimos del usuario IAM de S3 de imágenes (29/09/2026, tarea 57b del manual / P-58b de XYborg: consola deshabilitada, sin grupos ni boundary, una sola política inline limitada al bucket de imágenes de redes con `PutObject`, `PutObjectAcl`, `GetObject` y `GetBucketLocation`; no toca el bucket de backups. Veredicto: mínimo privilegio razonable. Ajustes opcionales —quitar `s3:GetObject` y acotar a `optica/*`— quedan para la tarea 80)
- [x] Probar una restauración real desde el backup de S3 (23/11/2026: 10/10 credenciales descifradas)
- [x] Generar las API keys de Zernio y pasar Owly a Zernio (26/11/2026, tarea 67)
- [x] Revocar `owly-n8n`, cancelar el plan de Dualhook y borrar de n8n las credenciales `Zernio API` y `DualHook Outbound` (03/12/2026, cierre de la tarea 67)
- [ ] Confirmar si `WhatsApp account` y `WhatsApp OAuth account` siguen en uso desde que Owly salió de Meta directo; si no, borrarlas
- [x] Entradas de Zernio en Bitwarden (carpeta `OPTICA`), creadas el 24/11/2026
- [x] Secreto del latido del backup (HAL-15): `.env`, credencial de n8n y Bitwarden (04/12/2026)
