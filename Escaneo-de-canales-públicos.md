# Escaneo de canales públicos

TelegramFileManager permite escanear canales públicos de Telegram para indexar y organizar su contenido, aunque no seas el propietario del canal.

---

## Qué es el escaneo de canales

El escaneo permite:
- **Indexar** todos los archivos multimedia del canal
- **Organizar** el contenido en carpetas locales
- **Descargar** archivos individuales o en lote
- **Reproducir** contenido en streaming
- **Exportar** a formatos como `.strm`

> **Importante**: La organización en carpetas se guarda localmente en tu base de datos. No modifica el canal original.

---

## Cómo escanear un canal

<img width="489" height="158" alt="image" src="https://github.com/user-attachments/assets/85954d5d-77f5-480c-a8d4-ab06e4bd5e18" />

### Paso 1: Acceder al canal
1. Busca el canal público en tu lista de canales
2. Si no lo tienes, únete primero mediante **"Unirse a canal"**

### Paso 2: Iniciar el escaneo
1. Expande el nombre del canal haciendo clic en él
2. Pulsa en el botón **"Refresh data"**

### Paso 3: Esperar el proceso
- La primera vez se escanean **todos** los mensajes del canal
- Se extraen los archivos multimedia de cada mensaje
- Los archivos se almacenan en la raíz bajo la carpeta `/files`

### Paso 4: Organizar
Una vez completado el escaneo:
- Accede al gestor de archivos del canal
- Organiza los archivos en carpetas y subcarpetas
- La estructura se guarda en tu base de datos local

---

## Escaneos posteriores

Cuando ejecutes **"Refresh data"** en un canal ya escaneado:

- Solo se añaden los **nuevos archivos** publicados desde el último escaneo
- Los archivos existentes **no se duplican**, aunque estén en carpetas diferentes
- El sistema detecta duplicados por ID de mensaje
- Tu organización de carpetas se **mantiene intacta**

---

## Tipos de contenido detectado

El escaneo indexa los siguientes tipos de archivos:

| Tipo | Extensiones comunes |
|------|---------------------|
| **Videos** | MP4, MKV, AVI, WebM, MOV |
| **Audio** | MP3, FLAC, WAV, OGG, M4A |
| **Imágenes** | JPG, PNG, GIF, WebP |
| **Documentos** | PDF, ZIP, RAR, 7Z |
| **Otros** | Cualquier archivo adjunto |

---

## Limitaciones

### Canales con muchos mensajes
- Los canales con miles de mensajes pueden tardar varios minutos en escanear
- El progreso se muestra en tiempo real
- Puedes cancelar y reanudar el escaneo

### Contenido no indexable
- Mensajes de solo texto (sin archivos)
- Stickers y GIFs inline
- Contenido eliminado antes del escaneo

### Permisos
- Solo puedes escanear canales donde eres miembro
- Algunos canales privados requieren invitación

---

## Diferencias con canales propios

| Característica | Canal propio | Canal público |
|----------------|--------------|---------------|
| Subir archivos | Sí | No |
| Eliminar archivos | Sí | No |
| Organizar en carpetas | Sí (persistente) | Sí (solo local) |
| Descargar archivos | Sí | Sí |
| Reproducir en streaming | Sí | Sí |
| Exportar a .strm | Sí | Sí |
| Backup/Restore | Sí | Sí |

---

## Casos de uso

### Bibliotecas multimedia
1. Únete a canales con películas, series o música
2. Escanea el contenido
3. Organiza por género, año, artista, etc.
4. Exporta a `.strm` para tu media center

### Repositorios de software
1. Únete a canales con software o recursos
2. Escanea los archivos disponibles
3. Organiza por categoría o sistema operativo
4. Descarga lo que necesites

### Archivos de documentación
1. Únete a canales con libros, papers o documentos
2. Escanea el contenido
3. Organiza por tema o autor
4. Accede cuando lo necesites

---

## Backup de la organización

Aunque no puedes modificar el canal original, puedes hacer backup de tu organización local:

### Exportar
1. Haz clic derecho en el canal
2. Selecciona **"Exportar backup"**
3. Se genera un archivo ZIP con la estructura de carpetas y metadatos

### Importar
1. Haz clic derecho en el canal
2. Selecciona **"Importar backup"**
3. Selecciona el archivo ZIP
4. Se restaura tu organización de carpetas

---

## Consejos

### Organización eficiente
- Crea una estructura de carpetas antes de empezar a organizar
- Usa nombres descriptivos para las carpetas
- Agrupa contenido similar

### Mantener actualizado
- Ejecuta **"Refresh data"** periódicamente
- Los nuevos archivos aparecerán en la carpeta raíz
- Muévelos a las carpetas correspondientes

### Rendimiento
- Evita escanear demasiados canales simultáneamente
- Los canales muy grandes pueden consumir bastante base de datos
- Considera limpiar canales que ya no uses
