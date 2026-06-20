# Nivel de turbidez de agua con IA

Proyecto para detectar y monitorizar la turbidez del agua usando visión por computador y modelos YOLO (Ultralytics).

## Estructura principal

- `Entrenamiento IA/` - Código y datos para entrenar el modelo (scripts de entrenamiento, datasets, pesos).
  - `main.py` - Orquestador del flujo de entrenamiento (descarga datos, entrena con `TurbidityModelTrainer`).
  - `My-First-Project-*` - Carpetas de dataset y configuraciones de entrenamiento.
  - `runs/` - Resultados de entrenamiento y pesos generados.
  - `src/` - Implementación del `trainer.py`.

- `turbidity_monitor/` - Aplicación de despliegue y monitorización.
  - `requirements.txt` - Dependencias del servicio.
  - `models/` - `best.pt` (modelo entrenado listo para inferencia).
  - `src/` - Código fuente de la API y lógica de inferencia:
    - `main.py` - Servidor FastAPI que expone frontend y endpoints (`/video_feed`, `/api/turbidity`).
    - `inference.py` - Generación de frames y lógica de inferencia (usa Ultralytics/OpenCV).
    - `database.py` - Registro de niveles de turbidez en MongoDB.
  - `static/index.html` - Interfaz web para visualizar el stream y datos.

## Requisitos

Instalar dependencias (recomendado en entorno virtual):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r turbidity_monitor\requirements.txt
```

Para entrenamiento, el script en `Entrenamiento IA` usa `ultralytics` y Roboflow; revisa `.env` para variables de entorno.

## Uso

1. Entrenamiento (opcional):
   - Configura `.env` con `ROBOFLOW_API_KEY`, `ROBOFLOW_WORKSPACE`, `ROBOFLOW_PROJECT`, `ROBOFLOW_VERSION`.
   - Ejecuta:

```powershell
python "Entrenamiento IA\main.py"
```

2. Inferencia / Monitor:
   - Asegúrate de tener un modelo en `turbidity_monitor\models\best.pt`.
   - Levanta la API:

```powershell
cd turbidity_monitor
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

   - Abre `http://localhost:8000/` para ver la interfaz.

## Configuración de la base de datos

El proyecto usa MongoDB (motor asíncrono `motor`). Configura la URL de conexión en variables de entorno o en `src/database.py` según tu despliegue.

## Contribución

1. Crea una rama feature.
2. Haz PR contra `main`.

## Licencia

Añade la licencia que prefieras (no incluida por defecto).
