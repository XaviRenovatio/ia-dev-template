# AI Usage Log

## Artefacto: PRD.md

Herramienta utilizada:
IA Generativa.

Uso realizado:
Se utilizó IA para apoyar la estructuración del documento de requisitos, organización de funcionalidades y definición de criterios de aceptación.

Validación humana:
Se revisaron los requisitos, restricciones de seguridad y alcance funcional antes de la entrega.


## Artefacto: ERD.md

Herramienta utilizada:
IA Generativa.

Uso realizado:
Se utilizó IA para proponer la estructura inicial del modelo entidad-relación del sistema.

Validación humana:
Se verificaron entidades, atributos y relaciones para mantener coherencia con los requisitos.


## Artefacto: ADR-001-ai-control.md

Herramienta utilizada:
IA Generativa.

Uso realizado:
Se utilizó IA para redactar una decisión arquitectónica relacionada con controles humanos y seguridad.

Validación humana:
Se revisó la decisión final y su alineación con buenas prácticas de desarrollo responsable con IA.

## Artefacto: Agente RAG

Herramienta utilizada:

IA Generativa.

Uso realizado:

Se utilizó IA para apoyar el diseño e implementación del agente RAG, incluyendo el retriever lexical sobre el PRD, el loop de percepción-decisión-acción, las herramientas y las barandas de seguridad.

Decisiones tomadas por la IA:

Se propuso una búsqueda lexical sobre el PRD y un límite máximo de pasos para evitar ciclos indefinidos.

Decisiones humanas:

Se validó que el agente no ejecute operaciones financieras y que las acciones sensibles requieran autorización humana.

Aprendizaje:

La implementación permitió comprobar que las propuestas generadas por IA deben ser revisadas y validadas mediante pruebas automatizadas.

## Artefacto: Eval Set y pruebas

Herramienta utilizada:

IA Generativa.

Uso realizado:

Se utilizó IA para apoyar la definición de casos de evaluación, pruebas de seguridad y escenarios adversariales, incluyendo prompt injection y consultas relacionadas con reembolsos.

Decisiones tomadas por la IA:

Se propusieron casos de prueba para verificar el comportamiento esperado del agente ante consultas normales y entradas potencialmente peligrosas.

Decisiones humanas:

Se revisaron y ajustaron los casos para asegurar que las pruebas comprobaran las restricciones reales del proyecto.

Aprendizaje:

El Eval Set permitió detectar errores en la implementación y comprobar mediante evidencia que el agente cumple las restricciones definidas.
