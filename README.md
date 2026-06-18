# Título del Proyecto: Análisis Inicial y Selección de Problema



## Descripción



El objetivo de este proyecto es aplicar técnicas avanzadas de Ciencia de Datos y Análisis Exploratorio de Datos (EDA) para identificar ineficiencias operativas, anomalías comerciales y patrones de riesgo en distintos entornos transaccionales y conductuales. Mediante la evaluación y comparación de múltiples fuentes de información, el proyecto busca seleccionar una problemática de alto impacto socioeconómico y proponer un marco analítico que optimice la toma de decisiones, mejore la gobernanza de los procesos y maximice la eficiencia en el uso de los recursos.



## Conjuntos de Datos Analizados



#### Órdenes de Compra y Licitaciones de ChileCompra (Mercado Público)



Base de datos masiva y detallada de las transacciones del Estado chileno (focalizada en el sector salud). Registra dimensiones completas de compradores institucionales, proveedores, códigos internacionales de productos (ONU/UNSPSC), plazos, modalidades de compra y montos financieros desglosados.



#### Medical Cost Personal Datasets (Costos de Seguros de Salud)



Muestra de 1,338 registros de beneficiarios de seguros de salud en EE. UU. que asocia variables demográficas (edad, género, región), biológicas (Índice de Masa Corporal) y conductuales (tabaquismo) con los costos médicos finales facturados de forma individual.



#### Métricas de Salud Mental Estudiantil y Uso de Dispositivos



Dataset centrado en dinámicas de bienestar juvenil que recopila métricas diarias de uso de tecnología (horas de pantalla, desbloqueos del smartphone) en contraste con hábitos de descanso (horas de sueño), rendimiento académico (horas de estudio), niveles de estrés y puntajes estandarizados de salud mental.



#### Historial de Transacciones e Indicadores del Mercado Financiero



Conjunto de datos de series temporales transaccionales de alta frecuencia que documenta el comportamiento de cotización de activos (precios de apertura, máximos, mínimos y cierre) en correlación con el volumen bruto de negociación diaria en el mercado.



## Resumen del EDA Inicial



El Análisis Exploratorio de Datos preliminar en los cuatro entornos reveló los siguientes hallazgos estructurales



1\.	En los datos de Mercado Público (Salud): Se detectó una asimetría extrema (sesgo a la derecha) en los montos de compra, lo que obligó al uso de transformaciones logarítmicas para su correcta visualización. Asimismo, el análisis por cajas (Box Plots) expuso una alta densidad de valores atípicos (outliers) en los precios unitarios de los ítems de un mismo rubro, conviviendo con una marcada pendiente de concentración de mercado liderada por un Top 10 de proveedores dominantes.



2\.	En el dataset de Seguros Médicos: Se constató que las correlaciones lineales puras con las variables continuas son moderadas, descubriéndose en el scatter plot una segmentación paramétrica trilineal. El hábito de fumar actúa como un interruptor de riesgo crítico que cuadruplica el piso del gasto médico por sobre el incremento inercial causado por el envejecimiento biológico.



3\.	En el dataset de Salud Mental: Se identificó un entramado de correlaciones lineales excepcionalmente altas. Existe una penalización directa del bienestar psicológico (correlaciones de -0.82 y -0.79) vinculada al uso de pantallas y desbloqueos diarios, lo que desplaza variables positivas como las horas de sueño y estudio. La edad demostró neutralidad absoluta en este ecosistema.



4\.	En los datos Financieros: El análisis de correlación expuso una multicolinealidad perfecta (1.0) entre los diferentes tipos de precios intradiarios, indicando redundancia de variables. El gráfico de dispersión validó una relación potencial inversa entre el precio y la liquidez, concentrándose los picos masivos de volumen exclusivamente en activos de bajo costo nominal.



# Problema Seleccionado: Sospecha de Sobreprecio en Licitaciones del Sector Salud



## Descripción del Problema



El problema central seleccionado es la ineficiencia del gasto fiscal debido a la presencia de sobreprecios (overpricing) en la adquisición de insumos, medicamentos y equipamiento médico a través de Mercado Público en el sector salud. Esta problemática se manifiesta en la alta dispersión de precios unitarios pagados por diferentes centros hospitalarios para productos idénticos bajo el mismo código ONU. El fenómeno se ve catalizado por barreras de entrada al mercado y una alta concentración en proveedores específicos, restándole capacidad de negociación y tracción competitiva al Estado.



## Justificación de la Elección

La elección de esta problemática responde a criterios de viabilidad analítica y de alto impacto en la ingeniería de procesos:



1. Granularidad y Estandarización: El dataset cuenta con codificación internacional jerárquica (UNSPSC), permitiendo una comparación limpia de valores unitarios puros (MontoNetoItemCLP) y controlando los sesgos por impuestos o despachos.
2. Patrones de Detección Viables: Los outliers densos identificados en la fase exploratoria prueban que la data posee la variabilidad necesaria para entrenar modelos predictivos o algoritmos de detección de anomalías.
3. Valor de Gobernanza: Resolver este problema permite diseñar reglas de negocio automatizadas y matrices de autorización (evolución del modelo RACI al enfoque RECIA) para optimizar los flujos de compras públicas.



## Objetivos Específicos



Objetivo 1: Desarrollar un algoritmo de limpieza y normalización que homologue las métricas de precios unitarios, aislando cargos, descuentos y tipos de moneda en el sector salud.



Objetivo 2: Implementar un modelo estadístico de detección de anomalías (basado en rango intercuartílico móvil o algoritmos supervisados/no supervisados) para identificar transacciones con sobreprecios significativos respecto a la media histórica del rubro.



Objetivo 3: Mapear el índice de concentración de mercado (HHI) por rubro para correlacionar la falta de oferentes con las tasas de sobreprecio encontradas.



Objetivo 4: Proponer un panel de control operativo (Dashboard) y reglas de escalamiento institucional para alertar de forma temprana desviaciones presupuestarias en el flujo de las órdenes de compra.



#### Instrucciones para Ejecutar



Para reproducir los análisis y ejecutar los cuadernos de código, siga estos pasos:



1\.	Clonar el Repositorio:



Bash

git clone https://github.com/usuario/analisis-licitaciones-salud.git

cd analisis-licitaciones-salud



2\.	Configurar el Entorno Virtual:

Se recomienda utilizar Python 3.10 o superior. Creación e instalación de dependencias:



Bash

python -m venv venv

source venv/bin/activate  # En Windows: venv\\Scripts\\activate

pip install -r requirements.txt



3\.	Preparación de los Datos:



* Descargue los archivos mensuales de ChileCompra desde el portal oficial de Datos Abiertos.
* 
* Deposite los archivos en la carpeta local /data/raw/.



4\.	Ejecución de los Notebooks:



* Inicie el servidor de Jupyter: jupyter notebook
* Ejecute el archivo 01\_EDA\_Inicial\_Seleccion.ipynb para visualizar el análisis comparativo de los cuatro conjuntos de datos.
* Ejecute el archivo 02\_Limpieza\_y\_Imputacion.ipynb donde se procesan los valores nulos (región, actividad de proveedor) y la conversión de columnas object a float.



Autores

\[Wilson Navarrete]: Proyecto – Responsable del Análisis Exploratorio, Modelamiento Estadístico e Ingeniería de Características.



Licencia

Este proyecto se distribuye bajo la licencia MIT. Sienta libre de utilizar, modificar y distribuir el código para fines académicos, de auditoría interna o desarrollo de soluciones analíticas de libre acceso, manteniendo los créditos correspondientes a los autores.

