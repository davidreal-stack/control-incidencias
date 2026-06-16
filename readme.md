🚀 Automatización de KPIs Logísticos - Fluidmaster
Este proyecto es una solución automatizada desarrollada en Python para procesar, limpiar y analizar reportes operativos (KPIs) de logística. El script transforma archivos Excel con formato inconsistente en dashboards estadísticos accionables, eliminando el trabajo manual y reduciendo el margen de error humano.

🛠️ Tecnologías Utilizadas
Python 3.x: Lenguaje base para la lógica de procesamiento.

Pandas: Motor principal para la manipulación y limpieza de datos a gran escala.

OpenPyxl: Motor de arquitectura visual para la generación de reportes en formato .xlsx con dashboards integrados.

OS: Gestión de archivos y directorios para la automatización de flujos de trabajo.

⚙️ Características Principales
Limpieza Inteligente: Identificación y eliminación automática de "ruido" en los datos (filas vacías, subtítulos de turno, errores de dedo).

Estandarización de Datos: Corrección automática de nombres de rutas y unificación de criterios para unidades titulares/auxiliares.

Motor de Incidencias: Detección automática de retrasos en inicio/llegada, fallas mecánicas, llantas ponchadas y falta de personal mediante palabras clave.

Dashboard Automático: Generación de un reporte final que incluye:

Tabla pivote con totales y porcentajes.

Gráficas de barras dinámicas integradas.

Formato condicional para identificar focos rojos de desempeño.

📊 Arquitectura del Proyecto
El flujo de trabajo garantiza que, sin importar el formato inicial del archivo, los datos terminen en una estructura uniforme antes de su análisis final.

📂 Estructura del Repositorio
Plaintext
/data
  ├── /raw           # Archivos fuente (Excel)
  └── /estadisticas  # Reportes generados (Dashboards)
/scripts
  └── main.py        # Motor principal de procesamiento
README.md

📈 ¿Por qué este proyecto?
Este proyecto demuestra mi capacidad para:

Entender procesos de negocio: Traducir necesidades logísticas (KPIs) a requerimientos técnicos.

Manejar excepciones: Crear código robusto capaz de lidiar con datos sucios o inconsistentes.

Entregar valor final: No solo entregar datos, sino dashboards listos para la toma de decisiones gerenciales.

💡 Instrucciones de Uso
Instala las dependencias: pip install pandas openpyxl

Coloca tus archivos Excel en la carpeta data/raw/.

Ejecuta python scripts/main.py.