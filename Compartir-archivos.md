# Compartir archivos

TelegramFileManager permite compartir archivos y carpetas con otros usuarios mediante enlaces públicos.

---

## Cómo funciona

Cuando compartes un archivo o carpeta:
1. Se genera un **token de acceso único**
2. Se crea una **URL pública** que incluye ese token
3. Cualquiera con el enlace puede acceder al contenido
4. El acceso no requiere autenticación

---

## Compartir un archivo

### Paso 1: Seleccionar el archivo
1. Navega hasta el archivo que quieres compartir
2. Haz clic derecho sobre él
3. Selecciona **"Compartir"**

### Paso 2: Configurar opciones
En el modal de compartir puedes configurar:
- **Nombre público**: Nombre que verán los usuarios
- **Descripción** (opcional): Información adicional

### Paso 3: Obtener el enlace
1. Haz clic en **"Generar enlace"**
2. Se mostrará la URL de acceso
3. Copia el enlace para compartirlo

---

## Compartir una carpeta

### Paso 1: Seleccionar la carpeta
1. Haz clic derecho sobre la carpeta
2. Selecciona **"Compartir carpeta"**

### Paso 2: Contenido incluido
Al compartir una carpeta se incluye:
- Todos los archivos de la carpeta
- Todas las subcarpetas y su contenido
- La estructura jerárquica se mantiene

### Paso 3: Obtener el enlace
1. Configura las opciones de compartir
2. Genera el enlace
3. Compártelo con quien desees

---

## Acceso a contenido compartido

### URL de acceso
El enlace de compartir tiene el formato:
```
http://tu-servidor:puerto/shared/{token}
```

### Interfaz de acceso
Los usuarios que accedan al enlace verán:
- Un explorador de archivos simplificado
- Lista de archivos/carpetas compartidos
- Opciones para descargar o reproducir

### Funciones disponibles
| Función | Disponible |
|---------|------------|
| Ver archivos | Sí |
| Descargar archivos | Sí |
| Reproducir multimedia | Sí |
| Subir archivos | No |
| Eliminar archivos | No |
| Modificar estructura | No |

---

## Gestionar contenido compartido

### Ver elementos compartidos
1. Accede al menú **"Compartidos"** en la barra lateral
2. Verás una lista de todo el contenido que has compartido

### Información mostrada
- Nombre del archivo/carpeta
- Fecha de creación del enlace
- Número de accesos (si está disponible)
- Token de acceso

### Dejar de compartir
1. Busca el elemento en la lista de compartidos
2. Haz clic en **"Eliminar"** o **"Dejar de compartir"**
3. El enlace dejará de funcionar inmediatamente

---

## Seguridad

### Tokens de acceso
- Cada enlace tiene un token único aleatorio
- Los tokens son suficientemente largos para evitar adivinación
- No hay límite de tiempo por defecto

### Recomendaciones
- Comparte solo con personas de confianza
- Elimina los enlaces cuando ya no sean necesarios
- No compartas contenido sensible
- Usa HTTPS si el contenido es privado

### Limitaciones de seguridad
- Cualquiera con el enlace puede acceder
- No hay autenticación de usuarios
- No hay registro de quién accede
- Los enlaces no expiran automáticamente

---

## Compartir desde archivos locales

También puedes compartir archivos desde el gestor de archivos locales:

1. Accede al **Gestor de archivos locales**
2. Navega hasta el archivo o carpeta
3. Haz clic derecho y selecciona **"Compartir"**
4. Genera el enlace

Los archivos locales compartidos se sirven directamente desde tu equipo.

---

## Casos de uso

### Compartir multimedia
- Comparte películas o series con amigos
- Crea bibliotecas compartidas de música
- Distribuye álbumes de fotos

### Colaboración
- Comparte documentos de trabajo
- Distribuye archivos de proyecto
- Proporciona acceso a recursos comunes

### Distribución
- Crea enlaces de descarga para software
- Distribuye contenido a múltiples usuarios
- Proporciona acceso temporal a recursos

---

## Diferencias con la exportación STRM

| Característica | Compartir | STRM |
|----------------|-----------|------|
| Acceso web | Sí | No |
| Descarga directa | Sí | No |
| Uso en media centers | Limitado | Óptimo |
| Requiere servidor activo | Sí | Sí |
| Interfaz visual | Sí | No |

---

## Solución de problemas

### El enlace no funciona
1. Verifica que el servidor esté ejecutándose
2. Comprueba que el puerto esté accesible
3. Verifica que el elemento no haya sido eliminado

### No puedo acceder desde fuera de la red local
1. Configura port forwarding en tu router
2. Usa una VPN para acceso remoto
3. Considera usar un servicio de túnel (ngrok, etc.)

### El archivo se descarga muy lento
- Verifica tu conexión a internet
- El ancho de banda de Telegram puede ser limitado
- Considera aumentar el preload para archivos pequeños
