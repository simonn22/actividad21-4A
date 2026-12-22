# Ejercicio 2B: Blog Lagrange en Amazon S3

!!! info "Modificación respecto al enunciado original"
    Siguiendo las instrucciones del profesor, este ejercicio se ha realizado desplegando el sitio estático en un **bucket público de Amazon S3** (con el mismo procedimiento del Ejercicio 1B), en lugar de utilizar **AWS Amplify**.

## Objetivo

Publicar en un bucket público de **Amazon S3** el blog desarrollado en el **Ejercicio 2A** (`actividad21-2A`), basado en **Jekyll** con el tema **Lagrange**. El sitio se compila localmente y se sirve directamente desde el punto de enlace de sitio web estático de S3.

---

## 1. Preparación y compilación del sitio

En el Ejercicio 2A el proyecto `actividad21-2A` se compilaba hacia la carpeta `docs/` para su publicación en GitHub Pages. Para desplegarlo en Amazon S3 necesitamos que se genere en `_site/` apuntando a la raíz del bucket (`baseurl: ""`).

### Ajuste de `_config.yml`

Guardamos una copia de respaldo del archivo original (`_config.yml.bak`) y configuramos `_config.yml` con `baseurl` vacío, la `url` correspondiente al punto de enlace web del bucket y la exclusión de directorios auxiliares (`docs/`, `vendor/`):

```yaml
url: "http://iaw-actividad21-2b-jimenezsimon.s3-website-us-east-1.amazonaws.com"
baseurl: ""

title: "actividad21-2A"
description: >-
  Blog de prácticas del módulo Implantación de Aplicaciones Web:
  servidores web, contenedores y despliegue.

exclude:
  - vendor/
  - docs/
  - amplify.yml
```

### Compilación en local

Ejecutamos la compilación estándar de Jekyll para generar los archivos estáticos en `_site/`:

```bash
cd actividad21-2A
bundle exec jekyll build
```

Comprobamos que en `_site/` se han generado correctamente `index.html`, `404.html`, las páginas del menú (`about.html`, `practicas.html`, `contact.html`), los artículos (`de-que-va-el-modulo.html`, `tarea-1a-iaw.html`, `tarea-1b-iaw.html`) y la carpeta `assets/`.

---

## 2. Creación y configuración del bucket en AWS S3

### 2.1. Creación del bucket y permisos públicos

1. En la consola de **Amazon S3**, creamos el bucket **`iaw-actividad21-2b-jimenezsimon`** en la región **`us-east-1`**.
2. En la pestaña **Permisos**, editamos **Bloquear acceso público** y desactivamos **Bloquear todo el acceso público**, confirmando el aviso.
3. En **Permisos → Política de bucket**, añadimos la política JSON que habilita el acceso de solo lectura (`s3:GetObject`) sobre todos los objetos del bucket:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "LecturaPublica",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::iaw-actividad21-2b-jimenezsimon/*"
        }
    ]
}
```

![Configuración de acceso público y política del bucket 2B](img/2b_bucket_politica.png)

### 2.2. Habilitación del alojamiento de sitios web estáticos

En la pestaña **Propiedades → Alojamiento de sitios web estáticos**, activamos la opción indicando:

- **Documento de índice:** `index.html`
- **Documento de error:** `404.html`

Al guardar la configuración, AWS genera el punto de enlace de sitio web estático del bucket:

```text
http://iaw-actividad21-2b-jimenezsimon.s3-website-us-east-1.amazonaws.com
```

![Alojamiento de sitios web estáticos habilitado en el bucket 2B](img/2b_bucket_config.png)

---

## 3. Subida de los archivos compilados

Desde la pestaña **Objetos → Cargar**, subimos el contenido íntegro de la carpeta `_site/` a la raíz del bucket (17 elementos en total: `index.html`, `404.html`, páginas HTML del menú y posts, `feed.xml`, `rss-feed.xml`, `sitemap.xml`, `robots.txt`, `favicon.ico` y el directorio `assets/`).

![Objetos cargados en la raíz del bucket S3 para el ejercicio 2B](img/2b_objetos_s3.png)

!!! tip "Alternativa mediante AWS CLI"
    Para sincronizar cambios posteriores desde la terminal se puede utilizar:
    ```bash
    aws s3 sync _site/ s3://iaw-actividad21-2b-jimenezsimon --delete
    ```

---

## 4. Comprobación del despliegue

### Portada y navegación del blog

Al abrir `http://iaw-actividad21-2b-jimenezsimon.s3-website-us-east-1.amazonaws.com` en el navegador, verificamos que el tema **Lagrange** carga correctamente sus hojas de estilo, la barra de navegación (*Acerca de*, *Prácticas*, *Contacto*) y las entradas publicadas (*Tarea 1B*, *Tarea 1A* y *¿De qué va el módulo?*).

![Blog Lagrange funcionando desde Amazon S3](img/2b_web_funcionando.png)

### Verificación de la página de error 404

Para comprobar la gestión de rutas inexistentes, accedemos a `http://iaw-actividad21-2b-jimenezsimon.s3-website-us-east-1.amazonaws.com/noexiste`. Amazon S3 devuelve automáticamente el archivo `404.html` personalizado del tema Lagrange:

![Página de error 404 personalizada en el bucket 2B](img/2b_web_404.png)
