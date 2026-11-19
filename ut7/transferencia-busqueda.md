# 7.5 y 7.6. Transferencia de Ficheros y Búsqueda Técnica

Elegir el método correcto para mover información depende del tamaño del archivo y del nivel de cifrado. Asimismo, resolver incidencias requiere seguir un **flujo de búsqueda metódico** (error literal + contexto + fuente oficial).

## Protocolos de transferencia y operadores de búsqueda

| Protocolo / Operador | Puerto / Sintaxis | Cifrado / Función | Cuándo utilizarlo |
| :--- | :--- | :--- | :--- |
| **FTP** | `21` (control) / `20` (datos) |  Sin cifrar (texto plano) | **Evitar:** expone credenciales en la red |
| **SFTP / SCP** | `22` (TCP sobre SSH) |  Cifrado SSH | Transferencia segura de archivos y copias |
| **HTTPS** | `443` (TCP) |  Cifrado TLS | Descargas web, repositorios Git y APIs |
| **`site:` y `"..."`** | `site:learn.microsoft.com "error"` | Operador de buscador | Restringe la búsqueda a documentación oficial |

## Transferencia segura en terminal

```bash
# Copiar un informe por SCP y abrir sesión interactiva SFTP
scp ./informe-ut7.pdf usuario@192.168.1.50:/home/usuario/documentos/
sftp usuario@192.168.1.50