# Ejercicio 3B: Sitio Chirpy en Amazon S3

!!! info "Modificación respecto al enunciado original"
    Siguiendo las instrucciones del profesor, este ejercicio se ha realizado desplegando el sitio estático en un **bucket público de Amazon S3** (con el mismo procedimiento del Ejercicio 1B), en lugar de utilizar **AWS Amplify sin Git**.

## Objetivo

Desplegar en un bucket público de **Amazon S3** el sitio web desarrollado en el **Ejercicio 3A** (`actividad21-3A`), basado en el tema libre de Jekyll **Chirpy** (*Apuntes y prácticas de IAW*), que previamente fue publicado en Netlify.

---

## 1. Preparación y compilación del sitio

A diferencia de los sitios alojados en GitHub Pages, el proyecto `actividad21-3A` ya estaba configurado para ejecutarse en la raíz del dominio en Netlify (`baseurl: ""`). Para publicarlo en Amazon S3 únicamente debemos asegurarnos de mantener `baseurl` vacío y actualizar la clave `url` en `_config.yml` con el endpoint del bucket:

```yaml
theme: jekyll-theme-chirpy
lang: es
timezone: Europe/Madrid

title: actividad21-3A
tagline: Apuntes y prácticas de IAW

url: "http://iaw-actividad21-3b-jimenezsimon.s3-website-us-east-1.amazonaws.com"
baseurl: ""
```

### Compilación en modo producción

El tema **Chirpy** optimiza sus recursos (CSS, JavaScript y metadatos SEO) cuando se compila con el entorno de producción. Ejecutamos:

```bash
cd actividad21-3A
JEKYLL_ENV=production bundle exec jekyll build
```

Verificamos que en `_site/` se hayan generado `index.html`, `404.html`, los archivos de la aplicación (`app.min.js`, `sw.min.js`, `feed.xml`, `sitemap.xml`, `robots.txt`) y las carpetas de secciones (`about/`, `archives/`, `assets/`, `categories/`, `contacto/`, `posts/`, `practicas/`, `tags/`).

---

## 2. Creación y configuración del bucket en AWS S3

### 2.1. Creación del bucket y política de acceso público

1. En la consola web de **Amazon S3**, creamos el bucket **`iaw-actividad21-3b-jimenezsimon`** en la región **`us-east-1`**.
2. En la pestaña **Permisos**, desactivamos **Bloquear todo el acceso público** y confirmamos la advertencia.
3. En **Permisos → Política de bucket**, aplicamos la siguiente política JSON de solo lectura pública:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "LecturaPublica",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::iaw-actividad21-3b-jimenezsimon/*"
        }
    ]
}
```

![Bloqueo de acceso público desactivado y política de bucket para el ejercicio 3B](img/3b_bucket_politica.png)

### 2.2. Alojamiento de sitios web estáticos

En **Propiedades → Alojamiento de sitios web estáticos**, habilitamos el alojamiento web con:

- **Documento de índice:** `index.html`
- **Documento de error:** `404.html`

Obtenemos el punto de enlace de sitio web estático del bucket:

```text
http://iaw-actividad21-3b-jimenezsimon.s3-website-us-east-1.amazonaws.com
```

![Configuración de alojamiento de sitios web estáticos en el bucket 3B](img/3b_bucket_config.png)

---

## 3. Subida del contenido al bucket

En la pestaña **Objetos → Cargar**, subimos el contenido completo de la carpeta `_site/` directamente a la raíz del bucket (15 elementos en raíz entre archivos y subcarpetas de Chirpy).

![Objetos del sitio Chirpy subidos a Amazon S3](img/3b_objetos_s3.png)

!!! tip "Sincronización con AWS CLI"
    Al igual que en los apartados anteriores, si posteriormente modificamos contenidos podemos recompilar y sincronizar automáticamente con:
    ```bash
    JEKYLL_ENV=production bundle exec jekyll build
    aws s3 sync _site/ s3://iaw-actividad21-3b-jimenezsimon --delete
    ```

---

## 4. Comprobación del sitio publicado

### Portada y secciones del tema Chirpy

Accedemos a `http://iaw-actividad21-3b-jimenezsimon.s3-website-us-east-1.amazonaws.com` y comprobamos que el sitio carga correctamente el tema oscuro de **Chirpy**, el avatar y la barra lateral de navegación (*Home*, *Categories*, *Tags*, *Archives*, *About*, *Prácticas*, *Contacto*), el buscador y las entradas publicadas.

![Sitio Chirpy funcionando desde Amazon S3](img/3b_web_funcionando.png)

### Verificación del documento de error 404

Al introducir una dirección inexistente en el navegador, Amazon S3 sirve correctamente la página `404.html` integrada en el diseño de Chirpy:

![Página de error 404 del tema Chirpy en Amazon S3](img/3b_web_404.png)
