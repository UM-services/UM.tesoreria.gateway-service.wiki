# Issues Cerrados - Gateway Service

## #27: docs: actualización de documentación y dependencias
**Creado:** 2025-03-29T15:30:37+00:00
**Cerrado:** 2025-03-29T15:38:14+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

- feat: agregado CHANGELOG.md siguiendo formato Keep a Changelog

- docs: actualizado README.md con instrucciones de Docker y mejoras en documentación

- chore: actualizadas dependencias (Spring Boot 3.4.4, Spring Cloud 2024.0.1)

- fix: corregida advertencia de LoadBalancer con Caffeine Cache

Closes #1

---

## #26: Actualización de Documentación y Dependencias
**Creado:** 2025-03-29T15:26:30+00:00
**Cerrado:** 2025-03-29T15:38:15+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

# Actualización de Documentación y Dependencias

## Descripción
Se han realizado actualizaciones significativas en la documentación y dependencias del proyecto:

### Cambios en Documentación
- Creación del archivo CHANGELOG.md siguiendo el formato Keep a Changelog
- Actualización del README.md con:
  - Instrucciones de Docker
  - Mejoras en la descripción de características
  - Actualización de enlaces de documentación
  - Mejora en la descripción de requisitos

### Actualizaciones de Dependencias
- Spring Boot actualizado a 3.4.4
- Spring Cloud actualizado a 2024.0.1

## Impacto
- Mejora en la documentación del proyecto
- Actualización de dependencias para mantener el proyecto al día
- Mejor seguimiento de cambios con el nuevo CHANGELOG

## Tareas Relacionadas
- [ ] Verificar compatibilidad de las nuevas versiones de Spring Boot y Spring Cloud
- [ ] Actualizar la documentación técnica con las nuevas características
- [ ] Revisar y actualizar los tests si es necesario

## Etiquetas
- documentation
- dependencies
- enhancement

## Prioridad
- Media

## Estimación
- 2 horas

---

## #25: docs: update documentation and dependencies
**Creado:** 2025-02-21T23:05:44+00:00
**Cerrado:** 2025-02-21T23:06:10+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

- Upgrade Spring Boot from 3.4.2 to 3.4.3
- Add author information to README
- Clarify Maven version requirements (3.9.x or higher)
- Add explicit mention of Caffeine Cache requirement
- Expand configuration section with cache settings
- Improve overall documentation clarity

Closes #24

---

## #24: Actualización de Documentación y Dependencias
**Creado:** 2025-02-21T23:04:17+00:00
**Cerrado:** 2025-02-21T23:06:12+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

# Actualización de Documentación y Dependencias

## Descripción
Se requieren actualizar varios aspectos de la documentación y las dependencias del proyecto:

### Actualizaciones de Versiones
- Spring Boot: 3.4.2 → 3.4.3
- Especificación más clara de la versión de Maven (3.9.x o superior)

### Mejoras en Documentación
1. Agregar información de autoría
   - ✒️ Autor: Daniel Quinteros

2. Clarificación de Requisitos
   - Especificación más precisa de versiones
   - Inclusión explícita de Caffeine Cache como requisito para producción

3. Ampliación de Sección de Configuración
   - Agregar mención a configuración de caché

## Cambios Necesarios
- [x] Actualizar versión de Spring Boot en pom.xml
- [x] Actualizar README.md con nueva información
- [x] Revisar compatibilidad de dependencias con Spring Boot 3.4.3

## Tipo
- [ ] Feature
- [ ] Bug
- [x] Documentation
- [x] Enhancement

## Labels
- documentation
- dependencies
- enhancement

---

## #23: feat: implement automated documentation system with GitHub Pages and …
**Creado:** 2025-02-15T02:22:56+00:00
**Cerrado:** 2025-02-15T02:23:39+00:00

**Milestone:** Documentación

**Labels:** documentation

…Wiki

- Add GitHub Pages configuration with Jekyll Cayman theme
- Set up automated Wiki generation from issues and milestones
- Create GitHub Actions workflow for daily documentation updates
- Add Python scripts for data fetching and content generation
- Update README with documentation links and project status
- Configure documentation structure in /docs directory

Closes #22

---

## #22: Implementación de Documentación Automática con GitHub Pages y Wiki
**Creado:** 2025-02-15T01:51:20+00:00
**Cerrado:** 2025-02-15T02:23:41+00:00

**Milestone:** Documentación

**Labels:** documentation

# Implementación de Documentación Automática con GitHub Pages y Wiki

## Descripción
Se ha implementado un sistema de documentación automática que incluye:

1. GitHub Pages
   - Configuración de Jekyll con tema Cayman
   - Estructura base de documentación en `/docs`
   - Página principal y secciones de documentación

2. Wiki Automática
   - Generación automática basada en issues y milestones
   - Actualización diaria mediante GitHub Actions
   - Contenido estructurado con secciones principales

3. GitHub Actions Workflow
   - Workflow `pages.yml` para automatización
   - Ejecución programada diaria
   - Triggers en push, issues y milestones
   - Generación de documentación usando Python

## Archivos Agregados
- `.github/workflows/pages.yml`
- `docs/_config.yml`
- `docs/index.md`
- `scripts/fetch_github_data.py`
- `scripts/generate_docs.py`
- `scripts/generate_wiki.py`
- Actualización del `README.md`

## Configuración Necesaria
- [ ] Habilitar GitHub Pages en la configuración del repositorio
- [ ] Verificar permisos del token GITHUB_TOKEN
- [ ] Habilitar la Wiki del repositorio

## Tipo
- [x] Feature
- [ ] Bug
- [ ] Documentation
- [ ] Enhancement

## Labels
- documentation
- automation
- enhancement

---

## #21: feat: upgrade Spring Boot to 3.4.2 and add Caffeine cache
**Creado:** 2025-01-31T20:05:58+00:00
**Cerrado:** 2025-01-31T20:06:15+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

- Update Spring Boot parent version from 3.4.1 to 3.4.2
- Add Caffeine cache dependency for improved caching capabilities
- Update ASCII banner with gateway service text

Closes #20

---

## #20: Actualización de dependencias y banner en gateway-service
**Creado:** 2025-01-31T20:03:48+00:00
**Cerrado:** 2025-01-31T20:04:04+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

## Cambios realizados

### 1. Actualización de versión Spring Boot
- Se actualizó la versión del parent de Spring Boot de 3.4.1 a 3.4.2

### 2. Nueva dependencia
- Se agregó la dependencia de Caffeine para manejo de caché:
```xml
<dependency>
<groupId>com.github.ben-manes.caffeine</groupId>
<artifactId>caffeine</artifactId>
</dependency>
```

### 3. Actualización del banner
- Se actualizó el archivo banner.txt con un nuevo diseño ASCII que incluye "gateway service"

## Motivación
- Mantener el proyecto actualizado con la última versión de Spring Boot
- Incorporar capacidades de caché con Caffeine
- Mejorar la identificación visual del servicio en el arranque

## Tipo de cambio
- [x] Actualización de dependencias
- [x] Mejora visual
- [ ] Bug fix
- [ ] Nueva funcionalidad

## ¿Requiere actualización de documentación?
No

## Notas adicionales
Los cambios son compatibles con la versión anterior y no requieren modificaciones adicionales en el código.

---

## #19: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-29T00:37:02+00:00
**Cerrado:** 2024-12-29T00:41:26+00:00

Sin descripción

---

## #18: Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-29T00:34:01+00:00
**Cerrado:** 2024-12-29T00:41:27+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #17: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T07:51:13+00:00
**Cerrado:** 2024-12-06T07:51:21+00:00

…doc 2.7.0

---

## #16: Upgrading versions
**Creado:** 2024-11-14T00:08:05+00:00
**Cerrado:** 2024-11-14T00:08:12+00:00

Sin descripción

---

## #15: Upgrading versions
**Creado:** 2024-10-29T09:39:22+00:00
**Cerrado:** 2024-10-29T09:39:31+00:00

Sin descripción

---

## #14: Upgrading versions
**Creado:** 2024-10-02T09:04:53+00:00
**Cerrado:** 2024-10-02T09:05:01+00:00

Sin descripción

---

## #13: Actuator Added
**Creado:** 2024-09-12T00:09:44+00:00
**Cerrado:** 2024-09-12T00:09:53+00:00

Sin descripción

---

## #12: Configuration changed
**Creado:** 2024-09-11T18:47:11+00:00
**Cerrado:** 2024-09-11T18:47:18+00:00

Sin descripción

---

## #11: Thining Dockerfile
**Creado:** 2024-09-09T09:24:22+00:00
**Cerrado:** 2024-09-09T09:24:28+00:00

Sin descripción

---

## #10: Update README.md
**Creado:** 2024-09-09T09:23:55+00:00
**Cerrado:** 2024-09-09T09:24:03+00:00

Sin descripción

---

## #9: Baja novedades fixed
**Creado:** 2024-07-29T22:50:28+00:00
**Cerrado:** 2024-07-29T22:50:34+00:00

Sin descripción

---

## #8: Implementando facturador
**Creado:** 2024-07-28T14:45:18+00:00
**Cerrado:** 2024-07-28T14:45:41+00:00

Sin descripción

---

## #7: Pipeline improved
**Creado:** 2024-07-27T16:02:13+00:00
**Cerrado:** 2024-07-27T16:02:21+00:00

Sin descripción

---

## #6: Upgrading versiones and moving to eureka
**Creado:** 2024-07-22T00:19:44+00:00
**Cerrado:** 2024-07-22T00:19:50+00:00

Sin descripción

---

## #5: Deleting config server
**Creado:** 2024-07-13T16:57:01+00:00
**Cerrado:** 2024-07-13T16:57:06+00:00

Sin descripción

---

## #4: Actualizando el repo
**Creado:** 2024-07-06T09:04:05+00:00
**Cerrado:** 2024-07-06T09:04:13+00:00

Sin descripción

---

## #3: Updating bootstrap.yml and updating spring boot version and adding Do…
**Creado:** 2024-03-25T18:45:57+00:00
**Cerrado:** 2024-03-25T18:46:03+00:00

…ckerfile.local

---

## #2: Dockerfile added
**Creado:** 2024-02-27T19:30:01+00:00
**Cerrado:** 2024-02-27T19:30:08+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2024-02-27T19:28:34+00:00
**Cerrado:** 2024-02-27T19:28:42+00:00

Sin descripción

---

