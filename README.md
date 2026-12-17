# Proyecto final integrador — Analítica de Datos

## Descripción

Este proyecto analiza la información histórica de clientes de AdventureWorksDW para formular una propuesta de campaña de marketing de bicicletas. Se reutilizan los resultados de los trabajos integradores anteriores, incluyendo las probabilidades del modelo de clasificación seleccionado, para evaluar la priorización de clientes, su factibilidad económica y el diseño de un piloto A/B.

El análisis busca determinar qué proporción de clientes conviene contactar y bajo qué condiciones tendría sentido implementar la campaña. Los escenarios económicos y las tasas de respuesta del piloto son hipotéticos.

## Desarrollo del proyecto

| Sección | Contenido |
|---|---|
| A | Antecedentes y resultados de los trabajos integradores anteriores |
| B | Priorización histórica de clientes mediante precisión y lift |
| C | Escenarios económicos, punto de equilibrio y sensibilidad al costo |
| D | Diseño del piloto A/B, tamaño muestral y presupuesto |
| E | Visualización de resultados y resumen ejecutivo |
| F | Reproducibilidad, bitácora y consideraciones éticas |
| G | Preparación de la defensa individual |

## Resultados principales

La cohorte histórica está compuesta por **18.484 clientes**. La evaluación del ranking utiliza los **4.621 clientes del conjunto de prueba**.

| Capacidad | Contactos seleccionados | Compradores históricos | Precisión | Lift |
|---|---:|---:|---:|---:|
| 10 % | 462 | 439 | 95,02 % | 1,9233 |
| **20 %** | **924** | **838** | **90,69 %** | **1,8357** |
| 30 % | 1.386 | 1.170 | 84,42 % | 1,7086 |

La recomendación es priorizar el **20 % de la población elegible** y realizar un piloto controlado antes de ampliar la campaña. Con los supuestos iniciales, el escenario de respuesta decreciente alcanza un beneficio de **7.931,20 u.m.** para esa capacidad.

El piloto propuesto requiere 1.047 clientes por grupo, 2.094 participantes en total y un presupuesto estimado de 5.435 u.m. Estos resultados son proyecciones; la respuesta causal deberá medirse mediante el experimento.

## Tecnologías utilizadas

- Python y Jupyter Notebook
- Pandas y NumPy para los cálculos y el análisis de datos
- SciPy para el cálculo del tamaño muestral
- Matplotlib para las visualizaciones
- SQL Server y AdventureWorksDW2022 como fuente histórica de datos
- ReportLab para generar el resumen ejecutivo en PDF
- Git y GitHub para el control de versiones

## Estructura del proyecto

| Archivo o carpeta | Descripción |
|---|---|
| `Proyecto_Final_Integrador.ipynb` | Notebook principal con las secciones A a F |
| `Resumen_Ejecutivo.pdf` | Resumen gerencial de una página |
| `Ficha_Individual.md` | Responsabilidades, commits, verificación personal y declaración de IA |
| `resultados/` | Tablas CSV agregadas y gráficos |
| `datos/` | Ubicación local del ranking histórico |
| `apoyo/` | Documentación complementaria y preparación de la defensa |
| `pruebas/` | Pruebas automatizadas |
| `requirements.txt` | Dependencias de Python |

## Instalación y ejecución

Desde la raíz del repositorio, instalar las dependencias en el entorno de Python:

```bash
python -m pip install -r requirements.txt
```

Abrir `Proyecto_Final_Integrador.ipynb` en PyCharm, VS Code o Jupyter, seleccionar el entorno de Python correspondiente y ejecutar todas las celdas en orden.

Para verificar el funcionamiento mediante las pruebas automatizadas:

```bash
python -m unittest discover -s pruebas -v
```

El notebook genera las tablas, gráficos y el resumen ejecutivo. La conexión a SQL Server es opcional para comprobar los conteos de la cohorte. Si se utiliza, se debe configurar el archivo local `.env` a partir de `.env.example`.

## Reproducibilidad y privacidad

El ranking original se conserva localmente en `datos/probabilidades_prueba.csv`. Si el archivo está disponible, el notebook verifica las puntuaciones, el orden y los resultados históricos. Si está ausente, reproduce las métricas de los tres cortes mediante los conteos agregados incorporados en la sección B.

Los datos individuales y las credenciales de acceso a SQL Server se mantienen excluidos del repositorio. Las métricas de compra histórica permiten priorizar clientes, pero no representan directamente la probabilidad de responder a una campaña.

## Uso de inteligencia artificial

Utilicé ChatGPT como herramienta de apoyo para estructurar el código a partir de mis trabajos integradores anteriores, revisar los cálculos, corregir errores y generar los documentos PDF del proyecto.
