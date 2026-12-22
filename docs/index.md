# Actividad 2.1 — Despliegue de Sitios Web Estáticos

Documentación técnica de los despliegues realizados en **Amazon Web Services (AWS)** para el módulo de **Implantación de Aplicaciones Web (IAW)** de 2.º de ASIR.

Este sitio está generado con **MkDocs** y el tema **Material for MkDocs**, y recoge paso a paso la publicación de los cuatro sitios web estáticos de la actividad utilizando buckets públicos de **Amazon S3**.

!!! info "Adaptación respecto al enunciado original"
    Siguiendo la modificación indicada por el profesor, los ejercicios **2B**, **3B** y **4B** se han realizado mediante **alojamiento de sitios web estáticos en un bucket público de Amazon S3** (siguiendo el mismo procedimiento que en el Ejercicio 1B), en lugar de utilizar **AWS Amplify**.

## Resumen de despliegues en Amazon S3

| Ejercicio | Proyecto origen | SSG / Tema | Bucket S3 (`us-east-1`) | Endpoint web estático |
| :--- | :--- | :--- | :--- | :--- |
| [Ejercicio 1B](ejercicio1B.md) | `actividad21-1A` | Jekyll (*Minima*) | `iaw-actividad21-1b-jimenezsimon` | `http://iaw-actividad21-1b-jimenezsimon.s3-website-us-east-1.amazonaws.com` |
| [Ejercicio 2B](ejercicio2B.md) | `actividad21-2A` | Jekyll (*Lagrange*) | `iaw-actividad21-2b-jimenezsimon` | `http://iaw-actividad21-2b-jimenezsimon.s3-website-us-east-1.amazonaws.com` |
| [Ejercicio 3B](ejercicio3B.md) | `actividad21-3A` | Jekyll (*Chirpy*) | `iaw-actividad21-3b-jimenezsimon` | `http://iaw-actividad21-3b-jimenezsimon.s3-website-us-east-1.amazonaws.com` |
| [Ejercicio 4B](ejercicio4B.md) | `actividad21-4A` | MkDocs (*Material*) | `iaw-actividad21-4b-jimenezsimon` | `http://iaw-actividad21-4b-jimenezsimon.s3-website-us-east-1.amazonaws.com` |

## Contenido de la documentación

- **[Ejercicio 1B](ejercicio1B.md):** Preparación, compilación y despliegue del blog Jekyll con tema *Minima* (`actividad21-1A`) en un bucket público de Amazon S3.
- **[Ejercicio 2B](ejercicio2B.md):** Adaptación y publicación del blog Jekyll con tema *Lagrange* (`actividad21-2A`) en Amazon S3, con capturas de configuración y verificación.
- **[Ejercicio 3B](ejercicio3B.md):** Compilación en producción y publicación del sitio Jekyll con tema libre *Chirpy* (`actividad21-3A`) en Amazon S3, con capturas de configuración y verificación.
- **[Ejercicio 4B](ejercicio4B.md):** Compilación y despliegue de esta propia documentación creada con MkDocs (`actividad21-4A`) en un bucket público de Amazon S3.

## Arquitectura común utilizada

En los cuatro apartados se emplea **Amazon S3** como servicio de almacenamiento y servidor web estático directo:

1. **Compilación local del sitio estático:** Jekyll genera los archivos finales en `_site/` y MkDocs en `site/`.
2. **Ajuste de rutas raíz:** Al servirse desde la raíz del punto de enlace del bucket S3, no existe subruta de proyecto (`baseurl: ""` en Jekyll y `site_url` apuntando a la raíz en MkDocs).
3. **Configuración del bucket público en S3:** Desactivación del bloqueo de acceso público, política JSON de solo lectura (`s3:GetObject`) y activación del alojamiento de sitios web estáticos (`index.html` y `404.html`).
4. **Publicación y verificación:** Carga del contenido compilado en la raíz del bucket y comprobación de páginas internas, recursos estáticos y página de error `404.html`.
