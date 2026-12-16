# Ejercicios A22

**Autor:** Oriol Luis Reyes

## 1. Instalación de sistemas operativos

### 1.1. Creación e instalación de SI-UT2-Linux

![Captura 1: instalación de Linux](images/a22/linux-01.png)

![Captura 2: instalación de Linux](images/a22/linux-02.png)

![Captura 3: instalación de Linux](images/a22/linux-03.png)

![Captura 4: instalación de Linux](images/a22/linux-04.png)

![Captura 5: instalación de Linux](images/a22/linux-05.png)

![Captura 6: instalación de Linux](images/a22/linux-06.png)

![Captura 7: instalación de Linux](images/a22/linux-07.png)

![Captura 8: instalación de Linux](images/a22/linux-08.png)

### 1.2. Actualización en Lubuntu

![Captura 1: actualización en Lubuntu](images/a22/lubuntu-01.png)

![Captura 2: actualización en Lubuntu](images/a22/lubuntu-02.png)

### 1.3. Caso práctico: EndeavourOS

![Captura: caso práctico de EndeavourOS](images/a22/endeavouros-01.png)

## 2. Creación e instalación de SI-UT2-Windows

### Capturas de Windows

![Captura 1: instalación de Windows](images/a22/windows-01.png)

![Captura 2: instalación de Windows](images/a22/windows-02.png)

![Captura 3: instalación de Windows](images/a22/windows-03.png)

![Captura 4: instalación de Windows](images/a22/windows-04.png)

![Captura 5: instalación de Windows](images/a22/windows-05.png)

## 3. Controladores

### Identificación del hardware

Explica qué utilidades usas para identificar la placa base **MSI PRO B850-S EVO** y la tarjeta de red.

En Windows puedes utilizar:

- **Información del sistema** (`msinfo32`): consulta el modelo y el fabricante de la placa base.
- **Administrador de dispositivos** (`devmgmt.msc`): revisa el apartado **Adaptadores de red**.
- Herramientas de diagnóstico o del fabricante, como **CPU-Z** (pestaña *Mainboard*) o **HWiNFO**.

### Desinstalación previa

1. Abre el **Administrador de dispositivos**.
2. Despliega **Adaptadores de red**.
3. Haz clic derecho en el adaptador de red y selecciona **Desinstalar el dispositivo**.

### Actualización paso a paso

1. Descarga previamente el controlador de red oficial desde la web de soporte de MSI para la placa **MSI PRO B850-S EVO** (o déjalo preparado).
2. En el **Administrador de dispositivos**, haz clic derecho en el adaptador de red.
3. Selecciona **Buscar controladores en mi equipo**.
4. Sigue el asistente y reinicia el equipo si lo solicita.
5. Comprueba en **Adaptadores de red** que el dispositivo aparece correctamente y verifica que la conexión sea estable.

> Incluye capturas de pantalla de la identificación del hardware, la desinstalación y los pasos de actualización.

## 4. Línea de comandos de Windows: winget

### Nivel básico

Busca aplicaciones y anota los identificadores exactos que aparecen en la columna **Id**:

```powershell
winget search VLC
winget search 7-Zip
winget search Notepad++
```

Por ejemplo: `VideoLAN.VLC`, `7zip.7zip` y `Notepad++.Notepad++`.

Instala 7-Zip:

```powershell
winget install --id 7zip.7zip -e
```

Muestra la información del paquete VLC:

```powershell
winget show --id VideoLAN.VLC -e
```

### Nivel intermedio

Lista las actualizaciones disponibles y actualiza solo Notepad++:

```powershell
winget upgrade
winget upgrade --id Notepad++.Notepad++ -e
```

Desinstala 7-Zip:

```powershell
winget uninstall --id 7zip.7zip -e
```

Exporta los programas instalados a `apps.json`:

```powershell
winget export -o apps.json
```

Importa la lista en otra máquina:

```powershell
winget import -i apps.json
```

### Nivel avanzado

Consulta las versiones disponibles de Node.js e instala una versión concreta:

```powershell
winget show --id OpenJS.NodeJS.LTS -e --versions
```

Instala Google Chrome en modo silencioso y acepta los acuerdos:

```powershell
winget install --id Google.Chrome -e --silent --accept-package-agreements --accept-source-agreements
```

Gestiona el origen `msstore`:

```powershell
winget source list
winget source disable --name msstore
winget source enable --name msstore
```

