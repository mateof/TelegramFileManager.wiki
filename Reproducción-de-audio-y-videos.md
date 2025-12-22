# Reproducción de audio y videos

TelegramFileManager incluye reproductores integrados para audio, video, imágenes y documentos PDF, permitiendo consumir contenido directamente sin necesidad de descargarlo.

---

## Reproducción en el navegador

### Cómo reproducir
- **Doble clic** en el archivo multimedia
- **Clic derecho** > **"Abrir"**
- El reproductor se abrirá automáticamente si el formato es compatible

---

## Reproductor de video

### Formatos soportados nativamente
- MP4 (H.264, H.265)
- WebM (VP8, VP9)
- OGG (Theora)

### Formatos con transcodificación
Requieren FFmpeg instalado:
- MKV
- AVI
- WMV
- MOV
- FLV
- Y otros formatos comunes

### Controles del reproductor
| Control | Función |
|---------|---------|
| **Play/Pause** | Reproducir o pausar |
| **Barra de progreso** | Navegar por el video |
| **Volumen** | Ajustar volumen |
| **Pantalla completa** | Expandir a pantalla completa |
| **Picture-in-Picture** | Ventana flotante (si el navegador lo soporta) |

### Transcodificación automática
Cuando reproduces un formato no soportado nativamente:
1. El sistema detecta que requiere transcodificación
2. FFmpeg convierte el stream a un formato compatible
3. El video se reproduce mientras se transcodifica

> **Nota**: La transcodificación consume recursos del servidor. Para archivos muy grandes, considera descargar el archivo.

---

## Reproductor de audio

### Formatos soportados
- MP3
- WAV
- OGG
- FLAC
- AAC
- M4A

### Controles del reproductor
| Control | Función |
|---------|---------|
| **Play/Pause** | Reproducir o pausar |
| **Barra de progreso** | Navegar por el audio |
| **Volumen** | Ajustar volumen |
| **Tiempo** | Muestra tiempo actual / duración total |

### Visualizador de audio
El reproductor incluye un visualizador en tiempo real que muestra:
- **Barras de frecuencia**: Análisis FFT del audio
- **Animación dinámica**: Las barras responden al contenido musical
- **Modo pausado**: Visualización estática cuando está en pausa

---

## Visor de imágenes

### Formatos soportados
- JPG / JPEG
- PNG
- GIF (animados incluidos)
- WebP
- BMP
- SVG

### Funciones
- Visualización a pantalla completa
- Zoom con rueda del ratón
- Navegación entre imágenes de la misma carpeta

---

## Visor de PDF

### Funciones
- Visualización de documentos PDF
- Navegación por páginas
- Zoom

---

## Configuración de reproducción

### Tamaño máximo de preload

<img width="729" height="615" alt="image" src="https://github.com/user-attachments/assets/3e7453fd-32ac-40ae-b4f4-dd7408c882ea" />

Configura el comportamiento de carga de archivos:

- **Archivos pequeños** (menores al límite configurado): Se descargan completamente antes de reproducir
- **Archivos grandes** (mayores al límite): Se sirven en streaming (enable range processing)

**Recomendación**:
- Conexión rápida: 50-100 MB
- Conexión lenta: 10-20 MB

### Habilitar transcodificación
En la configuración puedes activar/desactivar la transcodificación de video:
- **Activado**: Reproduce formatos no nativos mediante FFmpeg
- **Desactivado**: Solo reproduce formatos nativos del navegador

---

## Reproducción externa

### Obtener enlace de streaming
Para reproducir en un reproductor externo (VLC, MPC, etc.):

1. Haz clic derecho en el archivo
2. Selecciona **"Obtener enlace"** o **"Copiar URL de streaming"**
3. Pega el enlace en tu reproductor favorito

El enlace tiene el formato:
```
http://tu-servidor:puerto/api/video/stream/{idCanal}/{idArchivo}/{nombre}
```

### Usar con VLC
1. Abre VLC
2. Ve a **Medio** > **Abrir ubicación de red**
3. Pega el enlace de streaming
4. Haz clic en **Reproducir**

---

## Archivos STRM {#strm}

Los archivos `.strm` son archivos de texto que contienen una URL de streaming. Son utilizados por media centers como Emby, Jellyfin y Kodi.

### Qué es un archivo STRM
- Archivo de texto plano con extensión `.strm`
- Contiene una única línea con la URL del stream
- Los media centers lo interpretan como contenido reproducible

[Más información sobre archivos STRM](https://emby.media/support/articles/Strm-Files.html)

### Exportar a STRM

#### Archivo individual
1. Haz clic derecho en el archivo multimedia
2. Selecciona **"Exportar como .strm"**
3. Elige la ubicación de destino
4. Se creará un archivo `.strm` con el enlace de streaming

#### Carpeta completa
1. Haz clic derecho en la carpeta
2. Selecciona **"Exportar a .strm"**
3. Elige la carpeta de destino
4. Se crearán archivos `.strm` para cada archivo multimedia, manteniendo la estructura de carpetas

### Integración con Emby/Jellyfin

1. Exporta tus carpetas de películas/series a `.strm`
2. Configura la carpeta exportada como biblioteca en Emby/Jellyfin
3. El media center escaneará los archivos `.strm`
4. Al reproducir, el contenido se streaming directamente desde Telegram

### Integración con Kodi

1. Exporta tu contenido a archivos `.strm`
2. Añade la carpeta como fuente de contenido en Kodi
3. Kodi reconocerá los archivos como contenido reproducible
4. El streaming se realiza directamente desde el servidor

### Consideraciones
- El servidor de TelegramFileManager debe estar accesible desde el media center
- Para acceso remoto, configura port forwarding o usa una VPN
- Los archivos `.strm` son regenerables en cualquier momento

---

## Solución de problemas

### El video no se reproduce
1. Verifica que el formato sea compatible
2. Si requiere transcodificación, comprueba que FFmpeg esté instalado
3. Prueba con un archivo de menor tamaño
4. Verifica la configuración de transcodificación

### El audio no tiene visualizador
- El visualizador requiere un navegador moderno con soporte Web Audio API
- Comprueba que el audio se está reproduciendo correctamente

### El streaming es lento
1. Aumenta el tamaño de preload en configuración
2. Verifica tu conexión a internet
3. Reduce la calidad de transcodificación si es necesario

### Los archivos STRM no funcionan
1. Verifica que la URL del servidor sea accesible
2. Comprueba que el archivo `.strm` contiene la URL correcta
3. Asegúrate de que el media center tenga acceso de red al servidor
