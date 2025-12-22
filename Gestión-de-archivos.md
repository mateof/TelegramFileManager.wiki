# Gestión de archivos

El gestor de archivos de TelegramFileManager proporciona una interfaz familiar similar a un explorador de archivos tradicional.

---

## Interfaz del gestor de archivos

### Panel de navegación (izquierda)
- Árbol de carpetas del canal
- Navegación rápida entre directorios
- Indicadores de carpetas con contenido

### Panel principal (centro)
- Lista de archivos y carpetas
- Información de cada elemento (nombre, tamaño, fecha)
- Iconos según tipo de archivo

### Barra de herramientas (superior)
- Botones de navegación (atrás, adelante, arriba)
- Barra de ruta actual
- Botones de acciones (nueva carpeta, subir, descargar, etc.)
- Búsqueda

---

## Vistas disponibles

### Vista de lista
- Muestra archivos en formato de lista detallada
- Columnas: nombre, tamaño, tipo, fecha de modificación
- Ordenable por cualquier columna

### Vista de grid
- Muestra archivos como iconos grandes
- Ideal para contenido multimedia
- Previsualización de miniaturas para imágenes

---

## Operaciones con archivos

### Crear carpeta
1. Haz clic en **"Nueva carpeta"** en la barra de herramientas
2. Introduce el nombre de la carpeta
3. Confirma la creación

### Renombrar
1. Selecciona el archivo o carpeta
2. Haz clic derecho y selecciona **"Renombrar"**
3. Introduce el nuevo nombre
4. Confirma

O bien:
- Selecciona el elemento y pulsa **F2**

### Copiar
1. Selecciona los archivos/carpetas a copiar
2. Haz clic derecho y selecciona **"Copiar"**
3. Navega a la carpeta de destino
4. Haz clic derecho y selecciona **"Pegar"**

### Mover
1. Selecciona los archivos/carpetas a mover
2. Haz clic derecho y selecciona **"Cortar"**
3. Navega a la carpeta de destino
4. Haz clic derecho y selecciona **"Pegar"**

### Eliminar
1. Selecciona los archivos/carpetas a eliminar
2. Haz clic derecho y selecciona **"Eliminar"**
3. Confirma la eliminación

> **Nota**: Eliminar un archivo lo borra del canal de Telegram permanentemente (en canales gestionados). En canales públicos, solo se elimina la referencia local.

---

## Selección múltiple

### Seleccionar varios archivos
- **Ctrl + clic**: Añade/quita elementos individuales a la selección
- **Shift + clic**: Selecciona un rango de elementos
- **Ctrl + A**: Selecciona todos los elementos de la carpeta actual

### Acciones en lote
Con múltiples archivos seleccionados puedes:
- Descargar todos
- Mover todos
- Copiar todos
- Eliminar todos

---

## Búsqueda de archivos

### Búsqueda rápida
1. Usa la barra de búsqueda en la parte superior
2. Escribe el nombre o parte del nombre del archivo
3. Los resultados se muestran instantáneamente

### Filtros de búsqueda
- Buscar solo en la carpeta actual
- Buscar en todo el canal (incluyendo subcarpetas)
- Filtrar por tipo de archivo

---

## Información de archivos

Haz clic derecho en un archivo y selecciona **"Propiedades"** para ver:

| Campo | Descripción |
|-------|-------------|
| **Nombre** | Nombre del archivo |
| **Tamaño** | Tamaño en bytes/KB/MB/GB |
| **Tipo** | Tipo MIME del archivo |
| **Ubicación** | Ruta completa en el canal |
| **ID de mensaje** | ID del mensaje en Telegram |
| **Partes** | Número de partes (si está dividido) |
| **Hash** | MD5/XXHash del archivo (si está verificado) |

---

## Archivos divididos (Split)

Para archivos mayores al límite de Telegram (2GB), TelegramFileManager los divide automáticamente.

### Identificación
- Los archivos divididos muestran un indicador especial
- Se muestra el número de partes

### Descarga
- Al descargar, las partes se unen automáticamente
- El archivo final tiene el nombre original

### Verificación
- Se calcula el hash del archivo completo
- Se verifica la integridad tras la unión

---

## Estadísticas de directorio

Puedes ver estadísticas de una carpeta:

1. Haz clic derecho en la carpeta
2. Selecciona **"Estadísticas"**

Información mostrada:
- Número total de archivos
- Número de subcarpetas
- Tamaño total
- Distribución por tipo de archivo

---

## Arrastrar y soltar

### Subir archivos
- Arrastra archivos desde tu explorador de archivos local
- Suéltalos en el gestor de archivos
- Se abrirá el modal de subida

### Mover archivos
- Arrastra archivos dentro del gestor
- Suéltalos en la carpeta de destino
- Se moverán automáticamente

---

## Menú contextual

Haz clic derecho en un archivo para acceder a:

| Opción | Descripción |
|--------|-------------|
| **Abrir** | Abrir/reproducir el archivo |
| **Descargar** | Descargar a tu equipo |
| **Copiar** | Copiar al portapapeles |
| **Cortar** | Cortar para mover |
| **Renombrar** | Cambiar nombre |
| **Eliminar** | Borrar archivo |
| **Propiedades** | Ver información detallada |
| **Obtener enlace** | Generar enlace de streaming |
| **Compartir** | Crear enlace para compartir |
| **Exportar .strm** | Crear archivo STRM |

---

## Atajos de teclado

| Atajo | Acción |
|-------|--------|
| **Enter** | Abrir elemento seleccionado |
| **Delete** | Eliminar selección |
| **F2** | Renombrar |
| **Ctrl+C** | Copiar |
| **Ctrl+X** | Cortar |
| **Ctrl+V** | Pegar |
| **Ctrl+A** | Seleccionar todo |
| **Backspace** | Ir a carpeta superior |
| **F5** | Actualizar vista |

---

## Tipos de archivos soportados

### Reproducción directa
- **Video**: MP4, WebM, OGG
- **Audio**: MP3, WAV, OGG, FLAC
- **Imágenes**: JPG, PNG, GIF, WebP
- **Documentos**: PDF

### Con transcodificación
- **Video**: MKV, AVI, WMV, MOV, FLV (requiere FFmpeg)

### Solo descarga
- Cualquier otro tipo de archivo
