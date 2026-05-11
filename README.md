# GreenBite - Repositorio de Arquetipos

Este repositorio contiene el arquetipo base (plantilla) para los microservicios del proyecto GreenBite. 

## Analisis de la Solucion
Se ha seleccionado una **Arquitectura Hexagonal** (Puertos y Adaptadores) para garantizar que la logica de negocio (Suscripciones y Pedidos) este desacoplada de la tecnologia (Base de datos, API REST).

### Estructura de Carpetas Generada:
- **domain**: Entidades y reglas de negocio.
- **application**: Puertos (interfaces).
- **infrastructure**: Adaptadores (Controladores REST, JPA).

## Instrucciones de uso
1. Instalar el arquetipo en el repositorio local:
   `mvn install`
2. Generar un microservicio nuevo:
   `mvn archetype:generate -DarchetypeGroupId=com.greenbite.archetypes -DarchetypeArtifactId=greenbite-ms-template -DgroupId=com.greenbite.ms -DartifactId=[nombre-ms]`