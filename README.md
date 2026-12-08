
# FireRisk Madrid | DataMad 2026

### Análisis predictivo de incendios forestales y distribución inteligente de recursos

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)


> 179 municipios, recursos limitados y una pregunta: ¿cómo podemos utilizar los datos para anticiparnos a los incendios forestales?

## Sobre el proyecto

**FireRisk Madrid** es un proyecto desarrollado durante el hackathon **DataMad 2026**, cuyo objetivo es contribuir a la prevención de incendios forestales en la Comunidad de Madrid mediante el análisis de datos, el aprendizaje automático y la visualización interactiva de información.

La plataforma integra datos históricos de incendios, información meteorológica, variables territoriales y simulaciones climáticas para estimar el riesgo de incendios a nivel municipal y facilitar la planificación de los recursos preventivos disponibles.

El proyecto busca transformar grandes volúmenes de información en una herramienta accesible que permita tomar decisiones fundamentadas en datos.
 [Ver presentación del proyecto](FireRisk-DATAMAD-PRESENTACIÓN.pdf)

![Mapa interactivo de FireRisk Madrid](docs/demo/home.png)

---

## Problemática

Los incendios forestales representan una importante amenaza ambiental, social y económica.

La disponibilidad limitada de recursos destinados a la prevención plantea la necesidad de identificar qué municipios requieren una mayor atención y cómo distribuir dichos recursos de manera eficiente.

FireRisk Madrid propone una solución tecnológica que permite pasar de un enfoque reactivo a una planificación preventiva basada en datos.

## Objetivos

- Identificar los municipios con mayor riesgo de incendios forestales.
- Analizar patrones históricos, geográficos y temporales.
- Estudiar la relación entre las condiciones meteorológicas y la ocurrencia de incendios.
- Desarrollar modelos de estimación del riesgo diario y mensual.
- Analizar posibles escenarios climáticos futuros.
- Facilitar la distribución de los recursos preventivos.
- Apoyar la toma de decisiones mediante visualizaciones interactivas.

## El proyecto en cifras

| Indicador | Valor |
|---|---:|
| Municipios analizados | 179 |
| Registros históricos de incendios | 5.208 |
| Partes contrastados para el modelado | 1.052 |
| Periodo histórico | 2006-2023 |
| Periodo utilizado para el modelado | 2020-2023 |
| Escenarios climáticos futuros | 2027-2030 |
| Horizonte de previsión meteorológica | 7 días |

## Metodología

```mermaid
flowchart TD
    A[Obtención de datos] --> B[Limpieza y preprocesamiento]
    B --> C[Integración de fuentes]
    C --> D[Análisis exploratorio]
    D --> E[Modelado del riesgo]
    E --> F[Evaluación de modelos]
    F --> G[Visualización interactiva]
    G --> H[Planificación de recursos]
```

### 1. Obtención e integración de datos

Recopilación de información procedente de diferentes fuentes abiertas:

- Registros históricos de incendios forestales.
- Datos meteorológicos.
- Información demográfica.
- Cartografía municipal.
- Simulaciones climáticas.
- Zonas de alto riesgo de incendio.

### 2. Limpieza y procesamiento

- Limpieza y transformación de conjuntos de datos.
- Unificación mediante códigos municipales del INE.
- Agregación diaria y mensual de variables meteorológicas.
- Tratamiento de valores ausentes.
- Integración de información geográfica y temporal.

### 3. Modelado del riesgo

Desarrollo de modelos estadísticos y de aprendizaje automático para estimar la probabilidad de que se registre al menos un incendio en un municipio durante un periodo determinado.

Se utilizan modelos de regresión logística con regularización L2, comparando diferentes combinaciones de variables:

- Frecuencia histórica de incendios.
- Municipio.
- Mes y variables de calendario.
- Condiciones meteorológicas.
- Características territoriales.

### 4. Evaluación

Comparación de los modelos mediante diferentes métricas:

- ROC-AUC.
- Average Precision (AP).
- Brier Score.
- Log Loss.
- Precision.
- Recall.
- F1-Score.
- Matriz de confusión.

### 5. Visualización y planificación

Integración de los resultados en una aplicación web interactiva que permite consultar el riesgo, comparar municipios y simular la distribución de recursos preventivos.

---

## Funcionalidades principales

### Observatorio histórico de incendios

Permite explorar los registros históricos de incendios forestales de los 179 municipios de la Comunidad de Madrid.

Incluye mapas interactivos, información municipal y análisis de patrones temporales.

![Observatorio histórico](docs/demo/home.png)

### Perfil municipal

Consulta individualizada de cada municipio, permitiendo comparar su historial de incendios con las estimaciones de riesgo.

![Perfil municipal](docs/demo/profile.png)
![Perfil municipal](docs/demo/profile2.png)

### Escenarios climáticos futuros

Análisis de la posible evolución del riesgo de incendios entre 2027 y 2030 mediante simulaciones climáticas CMIP6.

Permite comparar diferentes campañas y visualizar los cambios en las estimaciones de riesgo.

![Escenarios climáticos](docs/demo/season.png)

### Previsión meteorológica

Consulta de las previsiones meteorológicas municipales para los próximos siete días.

Incluye información sobre:

- Temperatura.
- Precipitaciones.
- Viento.

Los datos meteorológicos se obtienen mediante Open-Meteo.

![Previsión meteorológica](docs/demo/weather.png)

### Simulador de distribución de recursos

Herramienta que permite distribuir un número limitado de visitas preventivas entre diferentes municipios en función de su probabilidad histórica mensual de incendio.

El usuario puede seleccionar:

- Mes de planificación.
- Número de municipios.
- Número de visitas disponibles.

La asignación utiliza una regla de proporcionalidad y restos mayores, garantizando que el número total de visitas asignadas coincide con los recursos disponibles.

Los resultados pueden exportarse en formato CSV.

![Simulador de recursos](docs/demo/planning.png)

---

## Resultados de los modelos

### Modelo mensual

| Modelo | ROC-AUC | AP | Brier Score |
|---|---:|---:|---:|
| Prevalencia global | 0,5000 | 0,0764 | 0,0709 |
| Frecuencia por mes | 0,6626 | 0,1186 | 0,0716 |
| Municipio + mes | 0,7571 | 0,2048 | 0,0700 |
| Clima y territorio | 0,7280 | 0,1636 | 0,0717 |
| Híbrido | 0,7621 | 0,2063 | 0,0709 |

El modelo híbrido obtiene el mayor ROC-AUC y Average Precision de los modelos mensuales comparados, mientras que el modelo basado en municipio y mes presenta el menor Brier Score de esta tabla.

### Modelo diario

| Modelo | ROC-AUC |
|---|---:|
| Prevalencia | 0,5000 |
| Calendario | 0,6691 |
| Municipio y calendario | 0,7596 |
| Municipio, calendario y tiempo antecedente | 0,7694 |

Estos resultados corresponden a evaluaciones retrospectivas y requieren validación adicional antes de su aplicación en un entorno operativo real.

 [Consultar documentación técnica](docs/PAPER_TECNICO.md)

## Tecnologías utilizadas

### Programación y procesamiento de datos

- Python
- NumPy
- Pandas
- SciPy
- OpenPyXL

### Machine Learning

- Scikit-learn
- Regresión logística
- Regularización L2
- Evaluación y calibración de modelos

### Desarrollo web

- HTML
- CSS
- JavaScript
- Servidor HTTP en Python

### Datos y formatos

- CSV
- JSON
- GeoJSON
- Excel

### Control de versiones

- Git
- GitHub

## Estructura del repositorio

```text
FireRisk-DataMad2026/
│
├── data/
│   ├── processed/         # Datos procesados
│   └── weather/           # Datos meteorológicos
│
├── docs/
│   ├── demo/              # Capturas de la aplicación
│   ├── FUENTES_DE_DATOS.md
│   ├── LIMITACIONES.md
│   ├── PAPER_TECNICO.md
│   └── PREDICCION_CAMPANAS.md
│
├── models/                # Modelos diarios y mensuales
├── results/               # Métricas y resultados
├── scripts/               # Scripts de actualización
├── sources/               # Registros originales EGIF
├── src/                   # Procesamiento y modelado
├── tests/                 # Pruebas
│
├── web/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── daily.js
│   ├── science.js
│   └── weather.js
│
├── app.py
├── requirements.txt
├── start_windows.bat
├── start_mac_linux.sh
├── LICENSE
└── README.md
```

## Fuentes de datos

| Fuente | Información |
|---|---|
| Comunidad de Madrid | Meteorología, cartografía y población |
| EGIF - MITECO | Registros históricos de incendios |
| Open-Meteo | Previsiones meteorológicas |
| CMIP6 | Simulaciones climáticas |
| Plan Anual de Incendios Forestales | Zonas de alto riesgo |

- [Portal de Datos Abiertos de la Comunidad de Madrid](https://datos.comunidad.madrid/)
- [Open-Meteo](https://open-meteo.com/)
- [MITECO](https://www.miteco.gob.es/)

📄 [Consultar fuentes y atribuciones completas](docs/FUENTES_DE_DATOS.md)

## Instalación y ejecución

### Requisitos

- Python 3.10 o posterior para ejecutar la demo.
- Navegador web.

### Windows

Ejecutar el archivo:

```bash
start_windows.bat
```

También se puede abrir haciendo doble clic sobre el archivo.

### macOS y Linux

```bash
sh start_mac_linux.sh
```

### Ejecución manual

```bash
python3 app.py
```

En Windows también se puede utilizar:

```bash
python app.py
```

La aplicación estará disponible en:

http://127.0.0.1:8501

La demostración utiliza la biblioteca estándar de Python y no requiere instalar las dependencias de entrenamiento de los modelos.

La actualización de las previsiones meteorológicas requiere conexión a Internet.

## Presentación y documentación

- [Presentación del hackathon (PDF)](FireRisk-DATAMAD-PRESENTACIÓN.pdf)
- [Presentación del hackathon (PowerPoint)](FireRisk-DATAMAD-PRESENTACIÓN.pptx)
- [Documento técnico (PDF)](docs/PAPER_TECNICO.pdf)
- [Metodología de predicción de campañas](docs/PREDICCION_CAMPANAS.md)
- [Fuentes de datos](docs/FUENTES_DE_DATOS.md)
- [Limitaciones](docs/LIMITACIONES.md)

## Impacto potencial

FireRisk Madrid busca demostrar cómo la ingeniería de datos y la inteligencia artificial pueden contribuir a la protección del medioambiente.

La plataforma pretende facilitar:

- La identificación de zonas prioritarias.
- La planificación de actuaciones preventivas.
- Una distribución más eficiente de los recursos.
- La interpretación de información ambiental.
- La toma de decisiones fundamentada en datos.
