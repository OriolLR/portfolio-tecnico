# 7.3 y 7.4. Documentación Ofimática y Comunicaciones

La documentación técnica debe ser **consistente, clara y viva** (actualizarse con cada cambio de versión). Según el objetivo, elegiremos editores visuales (**WYSIWYG**), texto plano (`.txt`) o **Markdown** (`.md`), que permite versionar manuales en Git y publicarlos con Docsify.

## Equivalencias de suites ofimáticas y protocolos de correo

Para comunicaciones formales se utiliza el **correo electrónico**, mientras que la **mensajería instantánea** (Teams, Slack) cubre la coordinación rápida en tiempo real.

| Servicio / Herramienta | Estándar / Protocolo | Puerto cifrado | Uso técnico recomendado |
| :--- | :--- | :--- | :--- |
| **Procesador de textos** | Writer (`.odt`) / Word (`.docx`) | — | Exportar siempre a `.pdf` para entregas finales |
| **Envío de correo** | **SMTP** | `587` (STARTTLS) / `465` (TLS) | Envío desde el cliente al servidor de correo |
| **Recepción sincronizada** | **IMAP** | `993` (SSL/TLS) | Sincroniza carpetas y mensajes en el servidor |

## Verificación de conectividad y conversión de documentos

```bash
# Comprobar apertura y negociación TLS hacia servidores de correo en Linux
nc -zv smtp.office365.com 587
openssl s_client -connect outlook.office365.com:993 -brief