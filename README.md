# 🏦 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub
## 📘 Descripción General

El proyecto simula un caso real del sector Salud, desde la creación y depuración de datos, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   └── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   └── pacientes_atendidos_por_servicio.png
│   └── distribución_por_sexo.png
│   └── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   └── job_jenkins1.png
│   └── job_jenkins2.png
│   └── job_jenkins3.png
│   └── job_jenkins4.png
│   └── job_jenkins5.png
│   └── job_jenkins6.png
│
├── git/
│   └── 1er_commit.png
│   └── 2do_commit.png
│   └── 3er_commit.png
│   └── 4to_commit.png
│   └── 5to_commit.png
│   └── 6to_commit.png
│   └── Implementación del main.png
│   └── Visualización de Datos y conclusiones.png
│
├── scripts/
│   └── 1_Crear_Carpetas.ipynb
│   └── 2_Crear_Estructura.ipynb
│   └── 3_Generar_Data_Turismo.ipynb
│   └── 4_Proceso_ETL.ipynb
│   └── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── README.md
```

# 🧱 Estructura de Datos Simulada
Archivo: pacientes.csv
Crear un archivo pacientes.csv en la carpeta /data con la siguiente estructura:
id_paciente	nombre	edad	sexo	distrito	servicio	fecha_atencion	monto
P001	Ana Torres	34	F	Miraflores	Odontología	2024-11-15	150
P002	Luis Pérez	42	M	Surco	Pediatría	2024-10-21	250
# 🔍 Fases del Proyecto
## 🧩 Fase 1 – Creación de Archivos
Crear carpetas data, database, reports, ci, git y scripts y estructura base del proyecto usando os y pathlib en tiempo de ejecución
## 🧩 Fase 2 – Definición de Esquema
Generar un archivo base CSV (base.csv) con la estructura indicada.
## 🧩 Fase 3 – Generación de Datos Aleatorios
Generar un archivo CSV (pacientes.csv) con 100000 registros simulados, que incluya campos nulos, NA, entre otros
## 🧩 Fase 4 – ETL (Limpieza de Datos)
•	Eliminar duplicados
•	Rellenar valores nulos en campos de transporte o destino
•	Formatear fechas
•	Validar tipos de datos
Guardar como pacientes_clean.csv.
## 🧩 Fase 5 – Carga en MongoDB
Crear base de datos SaludDigital_2026 y colección pacientes
Insertar los registros limpios desde CSV.
## 🧩 Fase 6 – Visualización de Datos
Usar matplotlib y pandas para mostrar:
1.	Gráfico de barras: número de pacientes atendidos por servicio.
2.	Gráfico circular: distribución por sexo.
3.	Histograma: distribución de edades.
4.	Reporte tabular: promedio de montos por distrito.

---

## 📊 Resultados Visuales

### 1. Número de Pacientes Atendidos por Servicio
![Pacientes atendidos por servicio](reports/pacientes_atendidos_por_servicio.png)

### 2. Distribución de Pacientes por Sexo
![Distribución por sexo](reports/distribución_por_sexo.png)

### 3. Distribución de Edades de los Pacientes
![Distribución de edades](reports/distribución_de_edades.png)

### 4. Promedio de Montos por Distrito (Gráfico y Reporte Tabular)
![Promedio de montos por distrito](reports/promedio_de_montos_por_distrito.png)

| Distrito | Total Pacientes | Monto Promedio (S/) | Monto Total (S/) | 
| :--- | :---: | :---: | :---: |
| Lince | 10997 | 424.99 | 4673599.26 |
| La Molina | 11015 | 424.76 | 4678710.96 |
| Trujillo | 11290 | 424.75 | 4795425.21 |
| San Isidro | 11086 | 423.48 | 4694741.58 |
| Miraflores | 33395 | 423.46 | 14141331.97 |
| Cajamarca | 11111 | 423.24 | 4702581.33 |
| Surco | 11106 | 422.45 | 4691765.32 |

---

## 💡 Conclusiones
* **Calidad de datos (ETL):** La etapa de transformación permitió depurar registros duplicados, estandarizar fechas heterogéneas al formato ISO (`YYYY-MM-DD`) e imputar valores faltantes (`NA`), garantizando integridad referencial y consistencia de tipos (`int` para edad y `float` para montos) antes de la carga en MongoDB.
* **Demanda de servicios médicos:** *Medicina General* concentra la mayor cantidad de atenciones tras la imputación de registros sin especialidad definida, seguida de manera equilibrada por especialidades de alta rotación como *Odontología*, *Pediatría* y *Cardiología*, lo que permite priorizar la asignación de turnos y recursos clínicos.
* **Perfil demográfico:** La distribución por sexo muestra una participación equilibrada entre pacientes femeninos y masculinos (junto con el segmento registrado como *No Especificado*), mientras que el histograma de edades evidencia una cobertura homogénea desde pacientes pediátricos hasta adultos mayores (1 a 90 años).
* **Comportamiento financiero por distrito:** El gasto promedio por atención se mantiene estable alrededor de los **S/ 425.00** en todas las sedes analizadas, destacando *Miraflores* en volumen total de atenciones debido a la consolidación de registros sin distrito asignado.
* **Integración DevOps / Big Data:** La combinación de Python, MongoDB, GitHub y Jenkins permitió automatizar el flujo completo de datos y validar cada entrega mediante ejecuciones continuas (*builds*) reproducibles.

---
```bash
## 👨‍💻 Autor
* **Miguel Ángel Muñoz Chugden**
* Curso: Tópicos Especiales en Inteligencia de Negocios – UNC
* Fecha: 14.12.2026
```