# Productos Service — Mejoras SonarQube

## Quality Gate personalizado
- Nombre: Estandar Universidad
- Condiciones: Bugs > 0, Coverage < 60%, Code Smells > 5, Duplicated Lines > 5%

## Comparativo de metricas
| Metrica | Antes | Despues |
|---------|-------|---------|
| Bugs | X | X |
| Code Smells | X | X |
| Cobertura | X% | X% |
| Quality Gate | Failed/Passed | Passed |

## Correcciones aplicadas
- Bug: `buscar()` lanza `NoSuchElementException` en vez de retornar null.
- Code Smell: inyeccion por constructor en `ProductoService`.
- Code Smell: uso de `isBlank()` y extraccion de `validarDatos()`.

## Capturas comparativas
![Dashboard antes](img/sonar-dashboard-antes.png)
![Dashboard despues](img/sonar-dashboard-despues.png)
![Quality Gate](img/sonar-quality-gate.png)

## CI con SonarQube
![CI](https://github.com/USUARIO/Cardenas-post2-u10/actions/workflows/ci.yml/badge.svg)

El workflow usa `SONAR_TOKEN` como secreto del repositorio.

## Ejecucion local
1. Levantar SonarQube con Docker.
2. Ejecutar `mvn clean verify`.
3. Ejecutar `mvn clean verify sonar:sonar -Dsonar.token=TU_TOKEN`.

## Notas
- Coloca las capturas en la carpeta `img/` con los nombres indicados.
