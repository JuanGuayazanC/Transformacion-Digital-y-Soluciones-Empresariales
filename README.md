# Transformación Digital y Soluciones Empresariales (TDSE)

Agrupa los laboratorios sobre el caso RetailGo y el proyecto del curso, el prototipo del Café Origen.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Autor

CÉSAR RENÉ BELTRÁN SOTELO  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)

Transformación Digital y Soluciones Empresariales (TDSE-201)  
Decanatura Ingeniería de Sistemas (ISIS)  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2  

## Proyectos destacados

- [Prototipo Café Origen](https://github.com/JuanGuayazanC/Cafe-Origen-Prototipo-TDSE): API en Python que gestiona los cambios de pedido entre compradores y productores de café, con reglas de negocio, idempotencia y 11 pruebas.

## Estructura del proyecto

```
📦 Transformacion-Digital-y-Soluciones-Empresariales
 ┣ 📂 Laboratorios/       # 🔗 Submódulos → Laboratorios 2 a 6 sobre el caso RetailGo
 ┃ ┣ 🔗 Prediccion-Abandono-AutoAI-RetailGo-TDSE       # Laboratorio 2: predicción de abandono con AutoAI
 ┃ ┣ 🔗 Capacidad-Reutilizable-Modelo-RetailGo-TDSE    # Laboratorio 3: de un modelo entrenado a una capacidad reutilizable
 ┃ ┣ 🔗 Mini-RAG-y-Agente-RetailGo-TDSE                # Laboratorio 4: Mini-RAG, embeddings y un primer agente
 ┃ ┣ 🔗 Escalabilidad-AWS-Lambda-RetailGo-TDSE         # Laboratorio 5: escalabilidad y elasticidad con AWS Lambda
 ┃ ┗ 🔗 Microservicios-Inversion-de-Control-RetailGo-TDSE        # Laboratorio 6: microservicios con inversión de control en Java
 ┣ 📂 Proyectos/          # 🔗 Submódulo → proyecto del curso
 ┃ ┗ 🔗 Cafe-Origen-Prototipo-TDSE                     # Prototipo del Café Origen: cambios de pedido a productores
 ┣ ⚙️ .gitmodules          # Rutas y URL de los submódulos
 ┗ 📄 README.md            # Este archivo
```

## Temas del curso

El curso trata cómo llevar una empresa a soluciones digitales, con el caso RetailGo como hilo conductor:

- Transformación digital y arquitectura de soluciones empresariales.
- Inteligencia artificial aplicada: AutoAI, RAG y agentes.
- Escalabilidad y elasticidad con computación serverless.
- Microservicios, inversión de control e inyección de dependencias.

## Cosas a tener en cuenta

- Cada actividad vive en su propio repositorio; el tipo de actividad está en la descripción de cada repositorio (`TIPO · descripción.`).
- Los laboratorios están numerados del 2 al 6, en el orden del curso; el laboratorio 1 no tiene repositorio.
- Los laboratorios se entregaron con Haider Andrés Rodríguez Maldonado; el proyecto del Café Origen es individual.
- Los proyectos tienen su propia estructura de README, distinta de la de las actividades.

## Herramientas

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![IBM watsonx](https://img.shields.io/badge/IBM%20watsonx-052FAD?style=flat-square&logo=ibm&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

- **IBM watsonx.ai (AutoAI):** predicción de abandono de clientes (laboratorio 2).
- **Python y Jupyter Notebook:** cuadernos de los laboratorios 2 a 5 y el prototipo del Café Origen.
- **AWS Lambda:** escalabilidad y elasticidad serverless (laboratorio 5).
- **Java y Maven:** microservicios con un contenedor de inversión de control hecho a mano, sin Spring (laboratorio 6).

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

> [!TIP]
> En GitHub, al entrar a la carpeta de una actividad se abre su repositorio, con su propio README.

> [!NOTE]
> Los laboratorios están en repositorios privados. Sin acceso, sus carpetas aparecen pero no se pueden abrir; el proyecto del Café Origen es público.
