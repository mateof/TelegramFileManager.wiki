# Gestión de canales

TelegramFileManager te permite gestionar tus canales de Telegram como sistemas de almacenamiento de archivos.

---

## Tipos de canales

### Canales propios (gestionados)
Son canales que tú has creado o donde tienes permisos de administrador. En estos canales puedes:
- Subir y eliminar archivos
- Crear estructura de carpetas
- Gestionar todo el contenido

### Canales públicos (no gestionados)
Son canales de terceros a los que te has unido. En estos canales puedes:
- Escanear y organizar el contenido localmente
- Descargar archivos
- La organización se guarda solo en tu base de datos local

---

## Lista de canales

Al acceder a la aplicación, verás la lista de todos tus canales de Telegram en el panel lateral izquierdo.

### Información mostrada
- **Nombre del canal** con su avatar (si está habilitado en configuración)
- **Icono de favorito** para canales marcados
- **Tipo de canal** (público/privado)

### Filtrar canales
- **Todos**: Muestra todos los canales disponibles
- **Favoritos**: Muestra solo los canales marcados como favoritos
- **Con carpetas**: Muestra canales que tienen estructura de carpetas

---

## Crear un nuevo canal

1. Haz clic en el botón **"Crear canal"** en la barra de herramientas
2. Introduce el nombre del canal
3. Selecciona si será público o privado
4. Confirma la creación

El nuevo canal aparecerá en tu lista y estará listo para subir archivos.

---

## Marcar como favorito

Los favoritos te permiten acceder rápidamente a tus canales más usados.

### Añadir a favoritos
1. Haz clic derecho sobre el canal
2. Selecciona **"Añadir a favoritos"**

O bien:
1. Expande el canal haciendo clic en él
2. Haz clic en el icono de estrella

### Quitar de favoritos
- Repite el mismo proceso para quitar el canal de favoritos

---

## Unirse a un canal

### Mediante enlace de invitación
1. Haz clic en **"Unirse a canal"**
2. Pega el enlace de invitación (formato `t.me/joinchat/...` o `t.me/+...`)
3. Confirma para unirte

### Mediante nombre de usuario
Para canales públicos:
1. Haz clic en **"Unirse a canal"**
2. Introduce el nombre de usuario del canal (sin @)
3. Confirma para unirte

---

## Salir de un canal

1. Haz clic derecho sobre el canal
2. Selecciona **"Salir del canal"**
3. Confirma la acción

> **Nota**: Salir de un canal no elimina los datos locales (organización de carpetas, etc.). Puedes limpiarlos manualmente desde las herramientas de mantenimiento.

---

## Eliminar un canal

> **Advertencia**: Esta acción es irreversible y solo está disponible para canales donde eres el propietario.

1. Haz clic derecho sobre el canal
2. Selecciona **"Eliminar canal"**
3. Confirma escribiendo el nombre del canal
4. El canal y todo su contenido será eliminado permanentemente

---

## Información del canal

Al expandir un canal, puedes ver:

- **ID del canal**: Identificador único en Telegram
- **Nombre**: Nombre del canal
- **Tipo**: Público o privado
- **Miembros**: Número de miembros (si está disponible)
- **Archivos**: Número de archivos indexados
- **Tamaño total**: Espacio ocupado por los archivos

---

## Acciones rápidas

Desde el menú contextual del canal (clic derecho):

| Acción | Descripción |
|--------|-------------|
| **Abrir gestor de archivos** | Abre el explorador de archivos del canal |
| **Refrescar datos** | Escanea nuevos archivos del canal |
| **Añadir/quitar favorito** | Gestionar favoritos |
| **Exportar backup** | Exportar estructura a ZIP |
| **Importar backup** | Restaurar estructura desde ZIP |
| **Salir del canal** | Abandonar el canal |
| **Eliminar canal** | Eliminar permanentemente (solo propietario) |

---

## Canales recomendados para uso

### Para almacenamiento personal
- Crea un **canal privado** para tus archivos personales
- Solo tú tendrás acceso
- Puedes organizar por carpetas temáticas

### Para compartir con otros
- Crea un **canal público** con nombre único
- Usa la función de compartir para generar enlaces a archivos específicos
- Los demás podrán ver y descargar el contenido

### Para media centers
- Crea un canal dedicado a películas, series o música
- Organiza en carpetas por categoría
- Exporta a .strm para usar con Emby/Jellyfin/Kodi
