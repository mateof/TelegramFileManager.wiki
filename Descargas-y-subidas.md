# Descargas y subidas

TelegramFileManager proporciona un sistema completo de gestión de transferencias con seguimiento de progreso, pausado y reanudación.

---

## Panel de transferencias

Accede al panel de transferencias desde el menú lateral o haciendo clic en el indicador de transferencias activas.

### Pestañas disponibles
- **Descargas**: Transferencias desde Telegram a tu equipo
- **Subidas**: Transferencias desde tu equipo a Telegram
- **Historial**: Transferencias completadas

---

## Descargar archivos

### Descarga individual
1. Haz clic derecho en el archivo
2. Selecciona **"Descargar"**
3. Elige la ubicación de destino
4. La descarga comenzará automáticamente

### Descarga múltiple
1. Selecciona varios archivos (Ctrl+clic o Shift+clic)
2. Haz clic derecho y selecciona **"Descargar"**
3. Todos los archivos se añadirán a la cola de descargas

### Descargar carpeta completa
1. Haz clic derecho en la carpeta
2. Selecciona **"Descargar carpeta"**
3. Se descargarán todos los archivos manteniendo la estructura de carpetas

---

## Subir archivos

### Subida mediante interfaz
1. Haz clic en **"Subir"** en la barra de herramientas
2. Selecciona los archivos de tu equipo
3. Confirma la subida

### Subida mediante arrastrar y soltar
1. Arrastra archivos desde tu explorador de archivos
2. Suéltalos en la ventana del gestor de archivos
3. Confirma la subida en el modal

### Subir carpeta
1. Haz clic en **"Subir carpeta"**
2. Selecciona la carpeta de tu equipo
3. Se subirán todos los archivos manteniendo la estructura

---

## Estados de transferencia

| Estado | Descripción |
|--------|-------------|
| **Pendiente** | En cola, esperando para iniciar |
| **En progreso** | Transferencia activa |
| **Pausado** | Pausado por el usuario |
| **Completado** | Transferencia finalizada correctamente |
| **Error** | Ocurrió un error durante la transferencia |
| **Cancelado** | Cancelado por el usuario |

---

## Controles de transferencia

### Durante la transferencia
- **Pausar**: Detiene temporalmente la transferencia
- **Reanudar**: Continúa una transferencia pausada
- **Cancelar**: Cancela la transferencia definitivamente

### En la cola
- **Priorizar**: Mueve la transferencia al principio de la cola
- **Eliminar**: Quita la transferencia de la cola

---

## Información de progreso

Para cada transferencia activa se muestra:

| Información | Descripción |
|-------------|-------------|
| **Nombre** | Nombre del archivo |
| **Tamaño** | Tamaño total del archivo |
| **Progreso** | Porcentaje completado y barra de progreso |
| **Velocidad** | Velocidad actual de transferencia |
| **Tiempo restante** | Estimación del tiempo restante |
| **Estado** | Estado actual de la transferencia |

---

## Gráfico de velocidad

El panel de transferencias incluye un gráfico en tiempo real que muestra:

- Velocidad de descarga actual
- Velocidad de subida actual
- Histórico de los últimos minutos

---

## Archivos grandes (Split)

### Subida de archivos grandes
Cuando subes un archivo mayor al límite de Telegram (2GB):

1. El archivo se divide automáticamente en partes
2. Cada parte se sube por separado
3. Se calcula y guarda el hash del archivo original
4. El progreso muestra el avance global

### Descarga de archivos divididos
Al descargar un archivo que fue dividido:

1. Se descargan todas las partes secuencialmente
2. Las partes se unen automáticamente
3. Se verifica el hash para asegurar la integridad
4. El archivo final tiene el nombre original

---

## Persistencia de tareas

TelegramFileManager puede recordar las transferencias pendientes para reanudarlas después de cerrar la aplicación.

### Habilitar persistencia
1. Ve a **Configuración**
2. Activa **"Persistir tareas"**
3. Opcionalmente, activa **"Reanudar al iniciar"**

### Funcionamiento
- Las transferencias pendientes se guardan en la base de datos
- Al reiniciar, aparecen en el panel de transferencias
- Puedes reanudarlas manualmente o automáticamente

### Tareas persistidas
En el panel de transferencias hay una pestaña **"Tareas persistidas"** donde puedes:
- Ver todas las tareas guardadas
- Reanudar tareas específicas
- Eliminar tareas obsoletas

---

## Configuración de transferencias

### Descargas simultáneas
Configura cuántas descargas pueden ejecutarse en paralelo:
- Valor bajo (1-2): Menor uso de ancho de banda, más estable
- Valor alto (5-10): Más rápido, mayor uso de recursos

### Tiempo entre transacciones
Añade un delay entre operaciones para evitar límites de Telegram:
- Recomendado: 500-1000 ms
- Aumentar si recibes errores de "flood wait"

### Verificación de hash
Habilita la verificación de integridad:
- MD5 o XXHash
- Más lento pero garantiza que el archivo es correcto
- Especialmente útil para archivos grandes

---

## Descargar a disco local

Además de descargar al navegador, puedes descargar directamente a una carpeta local:

1. Configura una **carpeta de descargas** en la configuración
2. Al descargar, selecciona **"Guardar en carpeta local"**
3. El archivo se guardará en la ruta configurada

---

## Solución de problemas

### La descarga se detiene
- Verifica tu conexión a internet
- Aumenta el tiempo entre transacciones
- Reduce las descargas simultáneas

### Error de "flood wait"
Telegram limita las solicitudes excesivas:
- Espera el tiempo indicado en el error
- Reduce la frecuencia de operaciones
- Aumenta el delay entre transacciones

### El archivo descargado está corrupto
- Habilita la verificación de hash
- Vuelve a descargar el archivo
- Verifica que el archivo original se subió correctamente

### La subida falla con archivos grandes
- Verifica que tienes espacio suficiente en la carpeta temporal
- Comprueba que el tamaño de división está configurado correctamente
- Asegúrate de tener una conexión estable
