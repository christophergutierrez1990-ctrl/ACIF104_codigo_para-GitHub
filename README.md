# ACIF104 — Sistema inteligente de recomendación de proveedores de mantenimiento

## 1. Descripción del proyecto

Proyecto académico desarrollado en el marco de la asignatura Aprendizaje de Máquina (ACIF104), orientado a la recomendación de proveedores externos para la ejecución de órdenes de trabajo (OT) de mantenimiento.

El sistema utiliza técnicas de aprendizaje automático para identificar patrones históricos de asignación y generar un ranking con tres alternativas de proveedores (Top-3).

Su propósito es facilitar la toma de decisiones, reducir la dependencia del conocimiento individual, favorecer la integración de nuevos colaboradores y contribuir a la continuidad operacional.

## 2. Objetivos

- Aplicar técnicas de aprendizaje automático a la gestión del mantenimiento.
- Identificar patrones de asignación de proveedores.
- Generar recomendaciones mediante clasificación multiclase.
- Facilitar la integración de nuevos trabajadores.
- Apoyar la toma de decisiones mediante una interfaz de consulta.
- Garantizar la reproducibilidad del entrenamiento del modelo.

## 3. Conjunto de datos

El proyecto utiliza un conjunto de datos sintéticos que representa un escenario operacional de mantenimiento, resguardando la confidencialidad de la información empresarial.

Las variables predictoras utilizadas son:

| Variable | Tipo |
|---|---|
| Región | Categórica |
| Familia de activo | Categórica |
| Actividad | Categórica |
| Criticidad | Categórica |
| Tipo de mantenimiento | Categórica |
| Año de fabricación del equipo | Numérica |

La variable objetivo corresponde al proveedor registrado en cada orden de trabajo.

Se excluyen variables posteriores a la asignación, como costos reales, estados de ejecución y fechas de cierre, para evitar fugas de información durante el entrenamiento.

## 4. Estructura del repositorio

```text
.
├── app/
│   ├── main.py
│   └── index.html
├── data/
├── models/
├── train.py
├── requirements.txt
└── README.md
```

| Archivo o directorio | Descripción |
|---|---|
| app/ | Backend e interfaz de usuario. |
| data/ | Conjunto de datos sintéticos. |
| models/ | Modelo entrenado y métricas de evaluación. |
| train.py | Script de entrenamiento del modelo. |
| requirements.txt | Dependencias necesarias para ejecutar el sistema. |
| README.md | Documentación técnica del proyecto. |

## 5. Metodología CRISP-DM

El desarrollo del proyecto se estructura mediante la metodología CRISP-DM.

| Etapa | Aplicación en el proyecto |
|---|---|
| Comprensión del negocio | Identificación de la problemática de asignación de proveedores de mantenimiento. |
| Comprensión de los datos | Caracterización del conjunto de datos sintéticos. |
| Preparación de los datos | Selección de variables, tratamiento de valores faltantes y transformación de datos. |
| Modelado | Entrenamiento de un perceptrón multicapa (MLP). |
| Evaluación | Análisis del desempeño predictivo mediante métricas de clasificación. |
| Despliegue | Implementación de una API mediante FastAPI y una interfaz HTML local. |

## 6. Arquitectura del modelo

El modelo implementado corresponde a una red neuronal de tipo Multilayer Perceptron (MLP), con una capa oculta de 32 neuronas.

Características principales:

- Clasificación supervisada multiclase.
- Capa oculta de 32 neuronas.
- Función de activación ReLU.
- Optimizador Adam.
- Sobremuestreo aplicado exclusivamente al conjunto de entrenamiento.
- Generación de probabilidades por proveedor.
- Ranking de las tres primeras recomendaciones.

El modelo constituye una herramienta de apoyo a la decisión y no realiza asignaciones automáticas de proveedores.

## 7. Requisitos de instalación

Para ejecutar el proyecto se requiere:

- Python 3.10 o superior.
- Git.
- Terminal o consola de comandos.
- Navegador web.

Las dependencias de Python se encuentran especificadas en el archivo `requirements.txt`.

## 8. Instalación y configuración

### Paso 1. Obtener el repositorio

Descargar el código fuente mediante la opción Code > Download ZIP de GitHub, descomprimir el archivo y abrir una terminal en la carpeta principal del proyecto.

### Paso 2. Crear un entorno virtual

```bash
python -m venv .venv
```

### Paso 3. Activar el entorno virtual

Windows:

```bash
.venv\Scripts\activate
```

macOS o Linux:

```bash
source .venv/bin/activate
```

### Paso 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

## 9. Entrenamiento del modelo

Desde la carpeta principal del proyecto, ejecutar:

```bash
python train.py
```

El script realiza la preparación de los datos, el entrenamiento y la evaluación del modelo.

La distribución temporal de los datos corresponde a:

| Conjunto | Proporción |
|---|---:|
| Entrenamiento | 70 % |
| Validación | 15 % |
| Prueba | 15 % |

El conjunto de prueba se reserva para la evaluación final del modelo.

Los resultados del entrenamiento se almacenan en:

```text
models/metrics.json
```

Este archivo permite consultar las métricas generadas por la ejecución y mantener la trazabilidad de los resultados experimentales.

## 10. Ejecución de la aplicación

Una vez completado el entrenamiento, iniciar el servidor mediante:

```bash
python -m uvicorn app.main:app --reload
```

Acceder a la interfaz de usuario desde el navegador:

http://127.0.0.1:8000

La documentación interactiva de la API se encuentra disponible en:

http://127.0.0.1:8000/docs

## 11. Servicios de la API

| Método | Ruta | Funcionalidad |
|---|---|---|
| POST | /predict | Generación de recomendaciones de proveedores. |
| GET | /health | Verificación del estado del servicio. |
| GET | /metrics | Consulta de métricas disponibles del sistema. |

## 12. Funcionamiento del sistema

El usuario ingresa las características de una orden de trabajo mediante la interfaz web.

El backend procesa las variables ingresadas y ejecuta el modelo entrenado para obtener las probabilidades asociadas a los proveedores.

Posteriormente, el sistema presenta las tres alternativas con mayor puntuación.

Flujo general:

```mermaid
flowchart TD
    A[Ingreso de orden de trabajo] --> B[Preprocesamiento de datos]
    B --> C[Modelo MLP]
    C --> D[Probabilidades por proveedor]
    D --> E[Ranking Top-3]
    E --> F[Evaluación del usuario]
    F --> G[Decisión de asignación]
```

La decisión final permanece bajo responsabilidad del trabajador.

## 13. Evaluación del desempeño

La evaluación considera métricas de clasificación multiclase, prestando especial atención al desempeño de los proveedores con menor representación.

Entre las métricas relevantes se encuentran:

- Accuracy.
- Precision macro.
- Recall macro.
- F1 macro.
- Top-3 accuracy.
- Log Loss.

Los resultados efectivamente generados por el script de entrenamiento pueden consultarse en el archivo `models/metrics.json`.

El informe académico debe mantener correspondencia con las métricas, configuraciones y funcionalidades de la versión del código utilizada para cada experimento.

## 14. Explicabilidad y monitoreo

El sistema incorpora mecanismos de explicación mediante perturbación de variables, orientados a facilitar la interpretación de las recomendaciones.

La explicación por perturbación no debe confundirse con una implementación formal de SHAP.

El monitoreo disponible permite observar el funcionamiento del servicio, su utilización y los errores registrados.

La evaluación de la calidad predictiva en producción requiere disponer de resultados reales de asignación.

## 15. Alcance y limitaciones

- El conjunto de datos utilizado es sintético.
- El sistema corresponde a un prototipo académico.
- Las recomendaciones reproducen patrones de asignación aprendidos durante el entrenamiento.
- El proveedor con mayor probabilidad no necesariamente corresponde a la alternativa operacional óptima.
- La decisión final requiere considerar disponibilidad, especialidad técnica, cobertura y carga operativa.
- La aplicación está configurada para ejecución local.
- Su utilización en producción requiere validación adicional y mecanismos de seguridad y autenticación.

## 16. Mejoras futuras

- Incorporación de restricciones operacionales y reglas de negocio.
- Integración de información actualizada sobre carga de trabajo.
- Evaluación de arquitecturas neuronales alternativas.
- Implementación de mecanismos avanzados de explicabilidad.
- Integración con sistemas de gestión del mantenimiento.
- Monitoreo del desempeño predictivo y detección de cambios en los datos.
- Validación mediante información operacional real debidamente autorizada.

## 17. Contexto académico

Asignatura: ACIF104 — Aprendizaje de Máquina.

Proyecto: Sistema inteligente de recomendación de proveedores para órdenes de trabajo de mantenimiento mediante aprendizaje automático.

Desarrollado con fines académicos y de investigación aplicada a la gestión del mantenimiento.
