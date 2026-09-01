# Postmortem Final — Proyecto LegacyPay

## 1. Qué funcionó

El proyecto permitió implementar un agente RAG capaz de consultar información del PRD mediante un retriever lexical y responder consultas relacionadas con las reglas del sistema. Se implementó un loop con límite de pasos (`MAX_STEPS = 5`) para controlar la ejecución del agente y evitar ciclos indefinidos.

También funcionaron correctamente las pruebas automatizadas y el Eval Set. Durante la validación final se obtuvieron 43 pruebas aprobadas y una cobertura del 95,08%, superando ampliamente el mínimo requerido del 60%. Además, Ruff confirmó que no existían errores de formato o calidad estática.

Se implementó trazabilidad mediante el archivo `logs/agent_run.jsonl` y una baranda de human-in-the-loop para impedir que el agente ejecute directamente operaciones financieras que requieren autorización humana.

## 2. Qué no funcionó

Durante la integración con GitHub Actions, el primer intento del CI falló debido a un problema de formato en `app/agent/loop.py`, específicamente por la ausencia de un salto de línea al final del archivo. El problema fue detectado por Ruff y corregido antes de continuar.

Posteriormente, el CI falló por cobertura insuficiente. Aunque las pruebas existentes pasaban, la cobertura inicial era de aproximadamente 34%, por debajo del 60% requerido. Al revisar los tests se detectaron además incompatibilidades entre algunas pruebas heredadas y el comportamiento actual del agente. Se corrigieron los casos necesarios y se volvió a ejecutar la suite.

El resultado final fue de 43 pruebas aprobadas, cobertura del 95,08% y Ruff sin errores.

## 3. Qué haría distinto

Desde el comienzo habría ejecutado localmente el mismo comando utilizado por el CI, incluyendo cobertura, en lugar de comprobar únicamente que los tests pasaran. Esto habría permitido detectar antes la diferencia entre “tests verdes” y “CI verde”.

También habría definido desde el inicio una estructura clara para las pruebas del agente RAG, separando los casos funcionales, los casos adversariales y las pruebas de seguridad. Esto habría reducido el trabajo de adaptación de algunos tests heredados del template.

## 4. Lecciones aprendidas

La principal lección fue que una implementación no puede considerarse terminada solamente porque el código funciona localmente. El proyecto debe validarse mediante pruebas, cobertura, linting, evaluaciones específicas y CI.

También se comprobó la importancia de mantener límites y controles humanos en un agente. El agente puede consultar información y proponer respuestas, pero las operaciones financieras sensibles deben permanecer bajo autorización humana.

Finalmente, el uso de IA resultó útil para acelerar la implementación y la generación de pruebas, pero las propuestas tuvieron que ser revisadas y verificadas mediante ejecución real. Los errores encontrados durante el proyecto demostraron la importancia de combinar asistencia de IA con validación humana, pruebas automatizadas y trazabilidad.
