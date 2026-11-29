# Temporada 2026 · MotoGP y Fórmula 1

Página web hecha en Angular para seguir la temporada 2026 de MotoGP y Fórmula 1: calendario de carreras, equipos, glosario, tabla del campeonato y una lista personal de pilotos favoritos.

Proyecto final del curso **Programación Frontend**.

**Página publicada:** [https://lucent-melba-47a363.netlify.app]

## Integrantes

| Integrante | Qué hizo |
| --- | --- |
| [Gilary Rugeles Avendaño] | Diseño base y estilos, navbar y footer, portada dividida en diagonal, páginas Resumen y Campeonato, página 404, guard y Mis pilotos favoritos (drag and drop) |
| [Salome Carmona Gaviria] | Servicios de cookies y sesión, banner de cookies, formularios de registro y login, página Carreras con geolocalización, páginas Equipos y Glosario, publicación en Netlify |

## Tecnologías

- Angular 21 (componentes standalone, signals y control flow `@if` / `@for`)
- Angular Router (rutas, parámetros y guard)
- Reactive Forms (formularios con validaciones)
- Angular CDK (drag and drop)
- HTML5 semántico y CSS con variables
- Cookies, localStorage y la API de geolocalización del navegador
- Mapa de OpenStreetMap
- Git y GitHub (ramas `main`, `develop` y `feature/...` con Pull Requests)
- Netlify (publicación)

## Funcionalidades

- **Portada:** pantalla dividida en diagonal; al pasar el mouse, cada lado se agranda y muestra 5 accesos.
- **Menús con rutas:** Resumen, Carreras, Equipos, Glosario y Campeonato, con el enlace activo resaltado.
- **Página 404** para direcciones que no existen.
- **Registro y login** con formularios reactivos, errores por campo y botón desactivado mientras hay errores.
- **Sesión:** se guarda en una cookie; el botón Salir la cierra.
- **Ruta protegida:** Mis pilotos favoritos solo se abre con sesión (guard).
- **Cookies:** banner para aceptar o rechazar. Se usan para la sesión, recordar el correo y recordar la última serie visitada.
- **Geolocalización:** en Carreras muestra un mapa y los 3 circuitos más cercanos. Si no se da permiso, se puede elegir una ciudad.
- **Drag and drop:** ordenar los pilotos favoritos arrastrándolos (también en el celular). El orden se guarda por usuario.
- **Responsive:** se adapta a celular (360 px), tablet (768 px) y computador (1280 px).

## Estructura del proyecto

    src/
      index.html          página base (HTML5, fuentes de Google Fonts)
      styles.css          todos los estilos, con variables CSS
      app/
        datos.ts          interfaces y datos de MotoGP y F1
        app.routes.ts     junta las rutas de las dos integrantes
        rutas-persona1.ts rutas de Persona 1
        rutas-persona2.ts rutas de Persona 2
        servicios/        cookies, usuarios, geolocalización y guard
        navbar/ footer/   componentes reutilizables
        inicio/ resumen/ carreras/ equipos/ glosario/ campeonato/
        favoritos/ login/ registro/ no-encontrada/

## Cómo ejecutarlo

Requisitos: Node.js 22 o más reciente y Angular CLI.

    git clone https://github.com/GilaryR/temporada-2026.git
    cd temporada-2026
    npm install
    ng serve

Luego abrir http://localhost:4200

Para crear la versión de producción:

    npm run build

El resultado queda en `dist/temporada-2026/browser`.

## Forma de trabajo en Git

- `main`: versión final.
- `develop`: junta el trabajo de las dos integrantes.
- `feature/...`: una rama por tarea, que se une a `develop` con un Pull Request.
- Cada archivo tiene una sola dueña, para evitar conflictos.