# TelegramFileManager

<img width="2499" height="890" alt="TFM Home" src="https://github.com/user-attachments/assets/f03ce413-a5d4-4465-a2a4-44d06d2e509f" />


**TelegramFileManager** es una aplicación web que te permite usar Telegram como un sistema de almacenamiento en la nube ilimitado. Gestiona tus archivos en canales de Telegram con una interfaz intuitiva similar a un explorador de archivos.

---

## Características principales

### Almacenamiento ilimitado
- Sube archivos de cualquier tamaño a tus canales de Telegram
- Los archivos grandes se dividen automáticamente (split) para superar los límites de Telegram
- Organiza tus archivos en carpetas y subcarpetas

<img width="1210" height="870" alt="TFM Configuration" src="https://github.com/user-attachments/assets/732fd3dd-5156-435f-a1d0-121d0f890878" />


### Gestión de archivos
- Explorador de archivos con interfaz familiar
- Crear, renombrar, copiar, mover y eliminar archivos y carpetas
- Búsqueda de archivos dentro de los canales
- Vista en grid para visualización rápida
- Soporte para favoritos en canales

<img width="2190" height="890" alt="TFM File Manager" src="https://github.com/user-attachments/assets/22942629-76f3-429c-bb07-4913292b4f85" />


### Reproducción multimedia
- [Reproductor de audio](Reproducción-de-audio-y-videos) con visualizador en tiempo real
- [Reproductor de video](Reproducción-de-audio-y-videos) con streaming directo
- Transcodificación automática de formatos no soportados (MKV, AVI, WMV, etc.)
- Visor de imágenes integrado
- Visor de PDF

### Transferencias

<img width="2505" height="772" alt="TFM Uploads list" src="https://github.com/user-attachments/assets/95e77403-9e1a-4453-85c5-102b51f94507" />


- [Descargas y subidas](Descargas-y-subidas) con seguimiento de progreso
- Pausar, reanudar y cancelar transferencias
- Múltiples descargas/subidas simultáneas
- Persistencia de tareas (las transferencias se reanudan tras reiniciar)
- Gráfico de velocidad en tiempo real

<img width="643" height="672" alt="TFM Upload info" src="https://github.com/user-attachments/assets/be8e7776-ab7c-4398-95c8-bce86d707d30" />


### Integración con aplicaciones externas
- Exportación de carpetas a archivos [.strm](Reproducción-de-audio-y-videos#strm) para Emby, Jellyfin, Kodi, etc.
- [Servidor WebDAV](WebDAV) integrado para montar como unidad de red
- Generación de enlaces directos para reproductores externos

### Compartir archivos
- [Compartir archivos y carpetas](Compartir-archivos) con enlaces públicos
- Control de acceso mediante tokens de invitación

### Canales públicos
- [Escanear canales públicos](Escaneo-de-canales-públicos) y organizar su contenido
- Unirse a canales mediante enlaces de invitación

### Administración
- [Panel de configuración](Instalación-y-configuración) completo
- [Herramientas de mantenimiento](Mantenimiento-y-administración) de base de datos
- Visor de logs integrado
- Monitoreo de recursos del sistema (CPU, memoria, disco)
- Verificación de actualizaciones desde GitHub

---

## Cómo funciona

### Con canales propios (gestionados por TelegramFileManager)

Crea un canal de Telegram (público o privado) y podrás:

- **Subir archivos** desde tu equipo sin límite de tamaño
- **Organizar** en carpetas y subcarpetas
- **Descargar** archivos individuales o carpetas completas
- **Reproducir** audio y video directamente en el navegador
- **Crear enlaces** para reproductores externos
- **Exportar a .strm** para media centers
- **Compartir** archivos o carpetas con otros usuarios
- **Backup/Restore** del sistema de archivos del canal

<img width="753" height="812" alt="TFM new channel" src="https://github.com/user-attachments/assets/f14a864f-7b7a-4e5f-9bd4-c7a11a052eff" />


### Con canales públicos (no gestionados)

En canales públicos de terceros podrás:

- **[Escanear](Escaneo-de-canales-públicos)** todos los archivos del canal
- **Organizar** el contenido en carpetas locales
- **Descargar** archivos individuales o en lote
- **Reproducir** multimedia en streaming
- **Exportar a .strm** para integración con media centers
- **Backup/Restore** de la organización local

<img width="502" height="475" alt="TFM Refresh data channel" src="https://github.com/user-attachments/assets/f434912e-d96d-446b-b36e-b097e71559f7" />


<img width="2190" height="890" alt="TFM File Manager" src="https://github.com/user-attachments/assets/f89a1fcc-cc34-4cb8-9eb9-cb4ca6373133" />


---

## Índice de documentación

1. [Instalación y configuración](Instalación-y-configuración)
2. [Gestión de canales](Gestión-de-canales)
3. [Gestión de archivos](Gestión-de-archivos)
4. [Descargas y subidas](Descargas-y-subidas)
5. [Reproducción de audio y videos](Reproducción-de-audio-y-videos)
6. [Escaneo de canales públicos](Escaneo-de-canales-públicos)
7. [Compartir archivos](Compartir-archivos)
8. [Integración WebDAV](WebDAV)
9. [Mantenimiento y administración](Mantenimiento-y-administración)

---

## Requisitos del sistema

- **MongoDB** - Base de datos para almacenar metadatos y configuración
- **Credenciales de Telegram API** - api_id y api_hash de [my.telegram.org](https://my.telegram.org)
- **FFmpeg** (opcional) - Para transcodificación de video
- **.NET 6.0+** - Runtime de la aplicación

---

## Stack tecnológico

| Componente | Tecnología |
|------------|------------|
| Framework | ASP.NET Core (Blazor Server) |
| Base de datos | MongoDB |
| API Telegram | WTelegramClient |
| UI | Syncfusion Blazor, Blazor Bootstrap |
| Logging | Serilog + MongoDB |
| Multimedia | FFmpeg |
| WebDAV | Implementación Python |
