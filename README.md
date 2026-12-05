# Clasificación del nivel de estrés con Random Forest

Proyecto de aprendizaje supervisado en Python que clasifica el nivel de estrés como `bajo`, `medio` o `alto`. Usa un modelo Random Forest de scikit-learn y una API con FastAPI para consultar predicciones.

## Instalación

Usa Python 3.14. El proyecto se verificó con Python 3.14.4.

```bash
git clone https://github.com/CrisMenCode/Modelo-supervisado-con-Random-Forest.git
cd Modelo-supervisado-con-Random-Forest
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

En Windows, usa `py -3.14 -m venv .venv` para crear el entorno y `.\.venv\Scripts\Activate.ps1` para activarlo desde PowerShell. Después, ejecuta el mismo comando de instalación de dependencias.

## Ejecutar la API

El repositorio incluye el modelo entrenado. Inicia el servidor con Uvicorn.

```bash
python -m uvicorn main:app --reload
```

La solicitud a `POST /predecir` requiere cuatro campos numéricos. [Probar en Swagger UI](http://127.0.0.1:8000/docs)

| Campo | Descripción |
| --- | --- |
| `horas_sueno` | Horas de sueño |
| `horas_trabajo` | Horas de trabajo |
| `actividad_fisica` | Valor de actividad física |
| `nivel_cansancio` | Nivel de cansancio |

Usa `curl` para enviar una solicitud desde la terminal.

```bash
curl -X POST http://127.0.0.1:8000/predecir \
  -H 'Content-Type: application/json' \
  -d '{"horas_sueno":8.0,"horas_trabajo":6.0,"actividad_fisica":1.5,"nivel_cansancio":3.0}'
```

La API devuelve el nivel de estrés en el campo `prediccion`.

```json
{
  "prediccion": "bajo"
}
```

Ejecuta `python main.py` para probar dos ejemplos en la terminal sin iniciar el servidor.

## Entrenamiento y evaluación

```bash
python entrenar.py
```

El script usa `nivel_estres` como variable objetivo y divide los 300 registros de `estres_dataset.csv` en 240 para entrenamiento y 60 para prueba. La división estratificada conserva aproximadamente la proporción de las clases. El modelo usa 100 árboles y pondera las clases según su frecuencia. Al terminar, el script imprime las métricas, el reporte por clase y la matriz de confusión, y reemplaza `modelo_estres.pkl` con el modelo recién entrenado.

| Métrica en el conjunto de prueba | Resultado |
| --- | ---: |
| Exactitud | 86,67 % |
| Exactitud balanceada | 52,89 % |

El conjunto de datos contiene 250 registros de estrés `bajo`, 47 de estrés `medio` y 3 de estrés `alto`. La exactitud balanceada da el mismo peso a cada clase. En esta evaluación, el modelo clasificó el único caso de estrés `alto` del conjunto de prueba como `medio`.

## Archivos del proyecto

| Archivo | Descripción |
| --- | --- |
| `main.py` | API de predicción y ejemplos de uso en la terminal |
| `entrenar.py` | Entrenamiento, evaluación y guardado del modelo |
| `estres_dataset.csv` | Datos de entrenamiento y prueba |
| `modelo_estres.pkl` | Modelo entrenado que carga la API |
| `requirements.txt` | Dependencias y sus versiones |
