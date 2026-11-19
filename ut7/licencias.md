# 7.1 y 7.2. Licencias de Software y Entornos Productivos

Antes de implantar una aplicación en un equipo o empresa es necesario analizar tanto su **propósito** (sistema, programación o aplicación) como su **marco legal** (licencia) y los **requisitos técnicos** del entorno productivo.

## Espectro de licencias y derechos de uso

El software libre garantiza las **4 libertades** (usar, estudiar/modificar, redistribuir y publicar mejoras), mientras que el software gratuito (*freeware*) suele ser de código cerrado.

| Modelo de licencia | Código fuente | Modificación y redistribución | Ejemplos reales |
| :--- | :--- | :--- | :--- |
| **Privativo (EULA)** | Cerrado | Prohibidas sin permiso; pago por derecho de uso | Windows, Microsoft 365, Photoshop |
| **Freeware / Shareware** | Cerrado | Uso gratuito (o prueba limitada); sin acceso al código | Chrome, Discord, WinRAR |
| **Copyleft fuerte (GPL)** | Abierto | Permitidas; las obras derivadas mantienen GPL | Kernel Linux, LibreOffice, GIMP |
| **Permisivo (MIT / BSD / Apache)** | Abierto | Permitidas citando autoría; integrables en software privativo | Node.js, FreeBSD, SQLite (CC0) |

## Comprobación de licencias y recursos en terminal

```bash
# Consultar la licencia de un paquete instalado en Linux (Debian/Ubuntu)
dpkg -s git
head -n 20 /usr/share/doc/git/copyright