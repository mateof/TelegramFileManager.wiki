# Mantenimiento y administración

TelegramFileManager incluye herramientas de administración para mantener el sistema funcionando correctamente.

---

## Panel de administración

Accede a las herramientas de administración desde el menú lateral en **Configuración**.

---

## Monitoreo del sistema

### Métricas en tiempo real

El sistema monitorea y muestra:

| Métrica | Descripción |
|---------|-------------|
| **CPU (proceso)** | Uso de CPU por TelegramFileManager |
| **CPU (sistema)** | Uso total del sistema |
| **Memoria** | RAM utilizada por la aplicación |
| **Disco** | Espacio disponible en disco |
| **Red** | Estadísticas de transferencia |

### Transferencias activas

Visualiza en tiempo real:
- Descargas en progreso
- Subidas en progreso
- Velocidad de transferencia
- Cola de tareas pendientes

---

## Visor de logs

### Acceder a los logs

1. Ve a **Configuración** > **Logs**
2. O accede directamente a `/logs`

### Filtros disponibles

| Filtro | Descripción |
|--------|-------------|
| **Nivel** | Debug, Information, Warning, Error, Fatal |
| **Logger** | Componente que generó el log |
| **Fecha** | Rango de fechas |
| **Versión** | Versión de la aplicación |
| **Búsqueda** | Texto libre en el mensaje |

### Información mostrada

Cada entrada de log incluye:
- Timestamp
- Nivel de severidad
- Componente (logger)
- Mensaje
- Datos adicionales (si los hay)
- Stack trace (para errores)

### Gestión de logs

- **Exportar**: Descarga los logs filtrados
- **Eliminar antiguos**: Limpia logs anteriores a una fecha

---

## Mantenimiento de base de datos

### Acceder al mantenimiento

1. Ve a **Configuración** > **Mantenimiento**
2. O haz clic en el icono de herramientas en un canal

### Herramientas disponibles

#### Reparar rutas de filtro
Corrige inconsistencias en las rutas de archivos:
1. Haz clic en **"Analizar rutas"**
2. Revisa los problemas detectados
3. Haz clic en **"Reparar"** para corregirlos

#### Reparar bases de datos
Ejecuta reparación general de la base de datos:
1. Haz clic en **"Reparar base de datos"**
2. El sistema verificará la integridad de los datos
3. Se corregirán automáticamente los problemas encontrados

#### Limpiar favoritos huérfanos
Elimina referencias a favoritos que ya no existen:
1. Haz clic en **"Limpiar favoritos"**
2. Se eliminarán las entradas huérfanas

#### Limpiar bases de datos huérfanas
Elimina colecciones de canales que ya no existen:
1. Haz clic en **"Limpiar DBs huérfanas"**
2. Confirma la operación
3. Se eliminarán las colecciones sin canal asociado

### Estadísticas de base de datos

Visualiza información sobre cada colección:
- Número de documentos
- Tamaño en disco
- Índices creados
- Última modificación

---

## Gestión de tareas persistidas

### Ver tareas guardadas

1. Ve a **Descargas** > **Tareas persistidas**
2. Verás todas las tareas guardadas en la base de datos

### Acciones disponibles

| Acción | Descripción |
|--------|-------------|
| **Reanudar** | Continuar la tarea desde donde se quedó |
| **Eliminar** | Eliminar la tarea de la base de datos |
| **Ver detalles** | Ver información completa de la tarea |

### Limpiar tareas obsoletas

Las tareas muy antiguas o inválidas pueden limpiarse:
1. Haz clic en **"Limpiar obsoletas"**
2. Se eliminarán tareas con más de X días o inválidas

---

## Limpieza de archivos temporales

### Carpeta temporal

TelegramFileManager usa una carpeta temporal para:
- Archivos en proceso de descarga
- Partes de archivos divididos
- Archivos de transcodificación

### Limpiar temporales

1. Ve a **Configuración** > **Mantenimiento**
2. Haz clic en **"Limpiar temporales"**
3. Se eliminarán archivos temporales antiguos

> **Precaución**: No limpies temporales mientras haya transferencias en progreso.

---

## Backup y restauración

### Exportar backup de un canal

1. Haz clic derecho en el canal
2. Selecciona **"Exportar backup"**
3. Se genera un archivo ZIP con:
   - Estructura de carpetas
   - Metadatos de archivos
   - Configuración del canal

### Importar backup

1. Haz clic derecho en el canal
2. Selecciona **"Importar backup"**
3. Selecciona el archivo ZIP
4. Confirma la restauración

### Qué incluye el backup

| Elemento | Incluido |
|----------|----------|
| Estructura de carpetas | Sí |
| Metadatos de archivos | Sí |
| Archivos reales | No (permanecen en Telegram) |
| Configuración | Sí |

---

## Verificación de actualizaciones

### Verificar nueva versión

1. Ve a **Configuración** > **Información**
2. Se muestra la versión actual
3. Se compara con la última versión de GitHub

### Tipos de versión

| Tipo | Descripción |
|------|-------------|
| **Estable** | Versión probada y recomendada |
| **Dev** | Versión de desarrollo con últimas funciones |

### Información de versión

- Versión actual instalada
- Última versión disponible
- Notas de la versión
- Enlace para descargar

---

## Reinicialización de servicios

### Reiniciar conexión MongoDB

Si hay problemas de conexión con la base de datos:
1. Ve a **Configuración** > **Mantenimiento**
2. Haz clic en **"Reiniciar conexión MongoDB"**
3. Se reestablecerá la conexión

### Reiniciar servidor WebDAV

Si el servidor WebDAV no responde:
1. Ve a **Configuración** > **WebDAV**
2. Haz clic en **"Reiniciar servidor"**
3. O detenlo y vuélvelo a iniciar

### Reconfigurar Serilog

Para aplicar cambios en la configuración de logs:
1. Modifica la configuración de logging
2. Haz clic en **"Reconfigurar Serilog"**
3. Los cambios se aplicarán sin reiniciar

---

## Cerrar sesión

### Cerrar sesión de Telegram

1. Ve a **Configuración** > **Cuenta**
2. Haz clic en **"Cerrar sesión"**
3. Confirma la acción

Esto:
- Cierra la sesión actual de Telegram
- Elimina las credenciales guardadas
- Requiere volver a autenticarse

---

## Consejos de mantenimiento

### Mantenimiento regular

- **Semanalmente**: Revisa los logs de errores
- **Mensualmente**: Limpia archivos temporales
- **Trimestralmente**: Ejecuta reparación de base de datos

### Antes de actualizar

1. Haz backup de tus canales importantes
2. Verifica que no haya transferencias en progreso
3. Revisa las notas de la versión

### Optimización de rendimiento

- Limpia tareas persistidas antiguas
- Elimina logs de más de 30 días
- Reduce el número de canales favoritos si es muy alto
- Considera aumentar los recursos si el sistema es lento

---

## Solución de problemas comunes

### La aplicación está lenta

1. Verifica el uso de CPU y memoria
2. Limpia archivos temporales
3. Reduce descargas simultáneas
4. Reinicia la aplicación

### Errores de base de datos

1. Reinicia la conexión MongoDB
2. Ejecuta reparación de base de datos
3. Verifica que MongoDB esté funcionando
4. Comprueba el espacio en disco

### Problemas de conexión con Telegram

1. Verifica tu conexión a internet
2. Aumenta el tiempo entre transacciones
3. Espera si hay errores de flood wait
4. Cierra sesión y vuelve a autenticarte

### Archivos corruptos

1. Habilita la verificación de hash
2. Vuelve a descargar el archivo
3. Verifica el archivo original en Telegram
