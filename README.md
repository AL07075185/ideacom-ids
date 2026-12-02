# ideacom IDS — Infrastructure & Device Status

[![Build Status](https://drone.ideacom.mx/api/badges/AL07075185/ideacom-ids/status.svg?ref=refs/heads/develop)](https://drone.ideacom.mx/AL07075185/ideacom-ids)
[![Versión](https://img.shields.io/github/v/release/AL07075185/ideacom-ids?label=versi%C3%B3n)](https://github.com/AL07075185/ideacom-ids/releases/latest)
![Java 21](https://img.shields.io/badge/Java-21-orange)
![Jakarta EE 11](https://img.shields.io/badge/Jakarta%20EE-11-blue)

Sistema ligero de **monitoreo de disponibilidad de dispositivos** para **ideacom**. Un agente instalado en cada equipo reporta su estado a una API REST en la nube, que detecta desconexiones, apagados y pérdidas de internet, guarda el historial y calcula la disponibilidad. Un panel web permite al área de soporte consultar el estado, aprobar equipos, ver el mapa de red, gestionar incidencias y generar reportes.

> Proyecto integrador del certificado **Desarrollo de proyectos con Java** (Universidad Tecmilenio), Taller de productividad basada en herramientas tecnológicas.
> Este es el **repositorio académico**: contiene la versión 1 (MVP) completa, publicada con autorización de ideacom para su evaluación. El producto es propiedad de ideacom y su evolución continúa en un repositorio privado de la empresa.

| | |
|---|---|
| **Producto en línea** | https://ids.ideacom.mx |
| **Versión actual** | [v1.1.0](https://github.com/AL07075185/ideacom-ids/releases/tag/v1.1.0) (GA, 26/11/2026), con `ids-api.war`, `ids-web.war` e `ids-agente.jar` adjuntos |
| **Documentación completa** | [Wiki del proyecto](https://github.com/AL07075185/ideacom-ids/wiki) |
| **Integración continua** | [Drone CI](https://drone.ideacom.mx/AL07075185/ideacom-ids): 55 pruebas JUnit en cada push y pull request |
| **Video de demostración** | [Ver en YouTube](https://www.youtube.com/watch?v=T6Isa3ZUkC0) (≈ 11 min) |

## Video de demostración

[![Video de demostración de ideacom IDS v1.1.0](https://img.youtube.com/vi/T6Isa3ZUkC0/hqdefault.jpg)](https://www.youtube.com/watch?v=T6Isa3ZUkC0)

Recorrido de la versión 1.1.0 en producción: infraestructura en AWS, instalación de los agentes, aprobación de equipos, monitoreo en vivo, reportes, seguridad y cómo se construyó el proyecto.

## Tabla de contenidos

**En este archivo (resumen ejecutivo)**
1. [Descripción](#descripción)
2. [Problema identificado](#problema-identificado)
3. [Solución](#solución)
4. [Arquitectura](#arquitectura)
5. [Inicio rápido](#inicio-rápido)
6. [Versiones](#versiones)
7. [Licencia](#licencia)

**En la wiki**

| Sección | Páginas |
|---|---|
| Requerimientos | [Servidores, Java, base de datos y paquetes](https://github.com/AL07075185/ideacom-ids/wiki/Requerimientos) |
| Instalación | [Ambiente de desarrollo](https://github.com/AL07075185/ideacom-ids/wiki/Instalacion-del-ambiente-de-desarrollo) · [Pruebas manuales y CI](https://github.com/AL07075185/ideacom-ids/wiki/Pruebas) · [Producción en AWS](https://github.com/AL07075185/ideacom-ids/wiki/Instalacion-en-produccion) · [Agente en Windows y Linux](https://github.com/AL07075185/ideacom-ids/wiki/Instalacion-del-agente) |
| Configuración | [Archivos del producto y de sus requerimientos](https://github.com/AL07075185/ideacom-ids/wiki/Configuracion) |
| Uso | [Manual de usuario](https://github.com/AL07075185/ideacom-ids/wiki/Manual-de-usuario) · [Manual del administrador](https://github.com/AL07075185/ideacom-ids/wiki/Manual-del-administrador) · [Solución de problemas](https://github.com/AL07075185/ideacom-ids/wiki/Solucion-de-problemas) |
| Contribución | [Guía de contribución](https://github.com/AL07075185/ideacom-ids/wiki/Contribucion) · [CONTRIBUTING.md](CONTRIBUTING.md) |
| Roadmap | [Funciones fuera de la versión 1](https://github.com/AL07075185/ideacom-ids/wiki/Roadmap) |
| Arquitectura | [Componentes, estados y cadena de desarrollo](https://github.com/AL07075185/ideacom-ids/wiki/Arquitectura) |

**Documentación técnica en el repositorio:** [contrato de la API y reglas de negocio](docs/api-y-reglas.md) · [modelo de datos](docs/modelo-datos.md) · [guía rápida de instalación](docs/INSTALACION.md)

## Descripción

ideacom IDS es una versión ligera de una plataforma de monitoreo de disponibilidad, pensada para la operación diaria del área de **Soporte y Servicios de TI** de ideacom:

- **Agente** de unos 60 KB, sin dependencias, para Windows y Linux: se registra solo, envía un latido cada 60 segundos y avisa cuando el equipo arranca o se apaga.
- **Detección automática** de desconexiones (3 latidos perdidos), pérdidas de internet y apagados normales, con historial de eventos por equipo.
- **Disponibilidad** de 24 horas, 7 días y 30 días; los apagados normales no cuentan como caída.
- **Panel web** con dashboard, inventario, mapa lógico de red, incidencias y administración por rol (ADMIN y USUARIO).
- **Reporte imprimible** de disponibilidad (Servlet + JSP + JSTL) y **exportación** a CSV y JSON.
- **Portabilidad**: importación de dispositivos con vista previa, y respaldo y restauración en JSON.

## Problema identificado

El área de soporte de ideacom se entera de las fallas **cuando el cliente llama**. El inventario de equipos se lleva en hojas de cálculo, no hay historial de caídas ni métricas de disponibilidad, y no existe evidencia objetiva para medir el servicio ni para justificar cambios de equipo.

Las soluciones comerciales cobran licencias o suscripciones por equipo, y las herramientas libres suelen ser pesadas, difíciles de mantener o envían telemetría a terceros. ideacom necesitaba una solución propia, ligera, segura y bajo su control.

## Solución

| Componente | Módulo | Función |
|---|---|---|
| Agente | `ids-agente` (JAR) | Registra el equipo con su inventario y envía un latido cada 60 s; guarda los eventos si pierde comunicación y explica la causa al volver |
| API REST | `ids-api` (WAR) | Recibe reportes, aplica la máquina de estados, detecta desconexiones cada 30 s, calcula la disponibilidad y genera el reporte |
| Panel web | `ids-web` (WAR) | Dashboard, dispositivos, mapa de red, incidencias y administración por rol |
| Común | `ids-common` (JAR) | Reglas de estado, cálculo de disponibilidad y DTO compartidos |

**Beneficios para ideacom:** detección de fallas antes de que llame el cliente, inventario actualizado automáticamente, métricas de disponibilidad para cada sitio y un producto propio que puede ofrecer a sus clientes.

## Arquitectura

Microservicios desplegables por separado que se comunican por REST/JSON sobre HTTPS: **Java 21** y **Jakarta EE 11** sobre **GlassFish 8**, **MySQL 8** y **Nginx** con HTTPS de Let's Encrypt en un VPS de **AWS Lightsail**.

![Arquitectura en producción](docs/img/arquitectura-produccion.png)

Detalle de componentes, máquina de estados, seguridad y cadena de CI en la [wiki: Arquitectura](https://github.com/AL07075185/ideacom-ids/wiki/Arquitectura).

```
├── ids-common/   reglas de negocio y DTO compartidos
├── ids-api/      API REST (JAX-RS, JPA, CDI, EJB timer) y reporte JSP
├── ids-web/      panel web (HTML, JavaScript, Bootstrap)
├── ids-agente/   agente de monitoreo (Java sin dependencias)
├── db/           esquema, datos iniciales y migraciones
├── deploy/       GlassFish, Nginx e instaladores del agente
└── docs/         documentación técnica y diagramas
```

## Inicio rápido

Requisitos: JDK 21, Maven 3.8+, GlassFish 8 y MySQL 8 (detalle en [Requerimientos](https://github.com/AL07075185/ideacom-ids/wiki/Requerimientos)).

```bash
git clone https://github.com/AL07075185/ideacom-ids.git
cd ideacom-ids
mvn -B clean verify                 # compila los 4 módulos y ejecuta las 55 pruebas JUnit
```

Después sigue la [instalación del ambiente de desarrollo](https://github.com/AL07075185/ideacom-ids/wiki/Instalacion-del-ambiente-de-desarrollo) para crear la base de datos, configurar GlassFish y abrir el panel en `http://localhost:8080/ids-web/`.

## Versiones

| Versión | Fecha | Milestone | Notas |
|---|---|---|---|
| [v1.1.0](https://github.com/AL07075185/ideacom-ids/releases/tag/v1.1.0) | 26/11/2026 | GA | Versión final, desplegada en producción |
| [v1.1.0-rc.1](https://github.com/AL07075185/ideacom-ids/releases/tag/v1.1.0-rc.1) | 25/11/2026 | RC | Validada con equipos reales |
| [v1.1.0-beta](https://github.com/AL07075185/ideacom-ids/releases/tag/v1.1.0-beta) | 25/11/2026 | Beta | MVP integrado y desplegado en AWS |

Flujo de trabajo: `master` (versiones liberadas con etiqueta), `develop` (integración, rama por defecto) y una rama `feature/…` o `fix/…` por issue, integrada con pull request y Drone CI en verde. Los requerimientos son issues con descripción, análisis y solución, organizados en los milestones Beta, RC, GA y Roadmap, y en un tablero Kanban de Zube.

## Autor

AL07075185 — Universidad Tecmilenio, 2026.

## Licencia

© 2026 ideacom. Todos los derechos reservados. El código se publica con fines académicos y de evaluación; no se otorga licencia de uso, copia ni distribución sin autorización de ideacom. Consulta el archivo [LICENSE](LICENSE).
