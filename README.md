# Transformación Digital y Soluciones Empresariales (TDSE)

Agrupa los laboratorios sobre el caso RetailGo y el proyecto del curso (prototipo del Café Origen).

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  
Escuela Colombiana de Ingeniería Julio Garavito

## Estructura del proyecto

```
Transformacion-Digital-y-Soluciones-Empresariales/
├── Laboratorios/
│   ├── Capacidad-Reutilizable-Modelo-RetailGo-TDSE/
│   ├── Escalabilidad-AWS-Lambda-RetailGo-TDSE/
│   ├── Mini-RAG-y-Agente-RetailGo-TDSE/
│   ├── Microservicios-SpringBoot-RetailGo-TDSE/
│   └── Prediccion-Abandono-AutoAI-RetailGo-TDSE/
└── Proyectos/
    └── Cafe-Origen-Prototipo-TDSE/
```

## Temas del curso

- Transformación digital y arquitectura de soluciones empresariales.
- Inteligencia artificial aplicada: AutoAI, RAG y agentes.
- Escalabilidad y elasticidad con computación serverless.
- Microservicios, inversión de control e inyección de dependencias.

## Cosas a tener en cuenta

- Cada submódulo es un repositorio independiente con su propio historial y README.

## Profesor

César René Beltrán Sotelo.

## Herramientas

- **IBM watsonx.ai (AutoAI)** — predicción de abandono de clientes.
- **Python** y **Jupyter Notebook** — modelos y laboratorios.
- **RAG y agentes** — Mini-RAG con embeddings y un agente que usa herramientas.
- **AWS Lambda** — escalabilidad y elasticidad serverless.
- **Java** y **Spring Boot** — microservicios con inversión de control.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes (laboratorios y proyecto), organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Transformacion-Digital-y-Soluciones-Empresariales.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
