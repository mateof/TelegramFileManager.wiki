# Instalación y configuración

Esta guía te ayudará a configurar TelegramFileManager desde cero.

---

## Requisitos previos

### 1. MongoDB
TelegramFileManager utiliza MongoDB para almacenar los metadatos de archivos, configuración y logs.

- Puedes usar una instancia local o en la nube (MongoDB Atlas)
- Versión recomendada: 5.0 o superior

### 2. Credenciales de Telegram API
Necesitas obtener un `api_id` y `api_hash` de Telegram:

1. Ve a [my.telegram.org](https://my.telegram.org)
2. Inicia sesión con tu número de teléfono
3. Ve a "API development tools"
4. Crea una nueva aplicación
5. Copia el `api_id` y `api_hash`

### 3. FFmpeg (opcional)
Para la transcodificación de video (formatos como MKV, AVI, WMV):

- Descarga FFmpeg desde [ffmpeg.org](https://ffmpeg.org/download.html)
- Añádelo al PATH del sistema o colócalo en la carpeta de la aplicación

---

## Primer inicio - Asistente de configuración

Al iniciar TelegramFileManager por primera vez, se mostrará el asistente de configuración (Setup).

### Paso 1: Configurar MongoDB

1. Introduce la cadena de conexión de MongoDB
   - Ejemplo local: `mongodb://localhost:27017`
   - Ejemplo Atlas: `mongodb+srv://usuario:password@cluster.mongodb.net`
2. Pulsa "Probar conexión" para verificar
3. Si la conexión es exitosa, continúa al siguiente paso

### Paso 2: Configurar credenciales de Telegram

1. Introduce tu `api_id` (número)
2. Introduce tu `api_hash` (cadena alfanumérica)
3. Guarda la configuración

### Paso 3: Iniciar sesión en Telegram

Tienes dos opciones para autenticarte:

#### Opción A: Código QR
1. Abre la app de Telegram en tu móvil
2. Ve a Ajustes > Dispositivos > Vincular dispositivo
3. Escanea el código QR mostrado en pantalla

#### Opción B: Número de teléfono
1. Introduce tu número de teléfono con código de país
2. Recibirás un código de verificación en Telegram
3. Introduce el código
4. Si tienes 2FA habilitado, introduce tu contraseña

---

## Panel de configuración

Una vez configurado, puedes acceder al panel de configuración desde el menú lateral.

### Configuración general

| Opción | Descripción |
|--------|-------------|
| **Notificaciones** | Habilitar/deshabilitar notificaciones toast |
| **Tiempo entre transacciones** | Delay en milisegundos entre operaciones de Telegram (evita rate limiting) |
| **Tamaño de división** | Tamaño máximo de cada parte al dividir archivos grandes (en MB) |
| **Descargas simultáneas** | Número máximo de descargas/subidas paralelas |
| **Verificar hash** | Verificar integridad de archivos con MD5/XXHash |
| **Mostrar imágenes de canal** | Mostrar avatares de los canales en la lista |

### Configuración de reproducción

| Opción | Descripción |
|--------|-------------|
| **Tamaño máximo de preload** | Archivos menores a este tamaño se descargan completamente antes de reproducir |
| **Habilitar transcodificación** | Transcodificar formatos de video no soportados nativamente |

### Configuración de persistencia

| Opción | Descripción |
|--------|-------------|
| **Persistir tareas** | Guardar estado de descargas/subidas para poder reanudarlas |
| **Reanudar al iniciar** | Reanudar automáticamente tareas pendientes al iniciar la aplicación |

### Configuración WebDAV

| Opción | Descripción |
|--------|-------------|
| **Habilitar WebDAV** | Activar el servidor WebDAV integrado |
| **Puerto** | Puerto en el que escuchará el servidor WebDAV |

---

## Archivos de configuración

### appsettings.json
Configuración principal de la aplicación ASP.NET Core:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "AllowedHosts": "*",
  "Kestrel": {
    "Endpoints": {
      "Http": {
        "Url": "http://0.0.0.0:5000"
      }
    }
  }
}
```

### Configuration/config.json
Credenciales de Telegram API (se crea automáticamente en el setup):

```json
{
  "api_id": 12345678,
  "hash_id": "tu_api_hash_aqui"
}
```

### MongoDB
La configuración general se almacena en MongoDB y se gestiona desde la interfaz web.

---

## Variables de entorno

Puedes configurar algunas opciones mediante variables de entorno:

| Variable | Descripción |
|----------|-------------|
| `MONGO_CONNECTION_STRING` | Cadena de conexión a MongoDB |
| `ASPNETCORE_URLS` | URL y puerto de la aplicación |
| `ASPNETCORE_ENVIRONMENT` | Entorno (Development/Production) |

---

## Docker (opcional)

Si prefieres usar Docker, puedes crear un `docker-compose.yml`:

```yaml
version: '3.8'
services:
  telegramfilemanager:
    image: telegramfilemanager:latest
    ports:
      - "5000:5000"
    volumes:
      - ./data:/app/data
      - ./Configuration:/app/Configuration
    environment:
      - MONGO_CONNECTION_STRING=mongodb://mongo:27017
    depends_on:
      - mongo

  mongo:
    image: mongo:5.0
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

---

## Solución de problemas

### Error de conexión a MongoDB
- Verifica que MongoDB esté ejecutándose
- Comprueba que la cadena de conexión sea correcta
- Si usas MongoDB Atlas, asegúrate de que tu IP esté en la whitelist

### Error de autenticación en Telegram
- Verifica que el `api_id` y `api_hash` sean correctos
- Asegúrate de usar el número de teléfono correcto con código de país
- Si tienes 2FA, ten la contraseña a mano

### Los videos no se reproducen
- Verifica que FFmpeg esté instalado y en el PATH
- Comprueba que la transcodificación esté habilitada en la configuración
- Algunos formatos pueden no ser compatibles

### Rate limiting de Telegram
- Aumenta el "Tiempo entre transacciones" en la configuración
- Reduce el número de descargas simultáneas
- Espera unos minutos si recibes errores de flood
