# Ejercicio 1B: Blog Jekyll (Minima) en Amazon S3

## Objetivo

Desplegar el blog estático creado en el **Ejercicio 1A** (`actividad21-1A`, basado en **Jekyll** con el tema por defecto **Minima**) utilizando únicamente **Amazon S3** como servidor web estático: sin CDN, sin HTTPS y sin compilación en la nube.

A diferencia de plataformas con despliegue integrado como GitHub Pages, en Amazon S3 debemos compilar el sitio previamente en local y configurar manualmente los permisos públicos, la política de lectura y el alojamiento de sitios web estáticos.

---

## 1. Preparación y compilación del sitio

### Ajuste de `baseurl` y `url` en `_config.yml`

En GitHub Pages, un sitio de proyecto se publica bajo una subruta (`https://simonn22.github.io/actividad21-1A/`), por lo que requiere `baseurl: "/actividad21-1A"`. Sin embargo, en un bucket de Amazon S3 el sitio vive directamente en la **raíz del dominio**, por lo que `baseurl` debe quedar vacío (`""`).

Antes de modificar la configuración, creamos una copia de seguridad del archivo preparado para GitHub Pages:

```bash
cd actividad21-1A
cp _config.yml _config.yml.bak
```

A continuación, editamos `_config.yml` dejando `baseurl` vacío y actualizando `url` con el punto de enlace de sitio web estático de nuestro bucket en la región `us-east-1`:

```yaml
title: actividad21-1A
email: jimenezcresposimon@gmail.com
description: >-
  Blog de prácticas del módulo Implantación de Aplicaciones Web:
  servidores web, contenedores y despliegue.
lang: es
timezone: Europe/Madrid
baseurl: ""
url: "http://iaw-actividad21-1b-jimenezsimon.s3-website-us-east-1.amazonaws.com"
```

!!! note "Importancia de `baseurl: \"\"`"
    Si no se vacía `baseurl`, los enlaces a hojas de estilo CSS, imágenes y páginas internas apuntarán a `/actividad21-1A/...` y devolverán errores `404 Not Found` en S3.

### Compilación del sitio

Generamos la versión estática del blog mediante Bundler y Jekyll:

```bash
bundle exec jekyll build
```

Comprobamos que la carpeta `_site/` contiene tanto el documento de inicio como la página de error personalizada:

```bash
ls -la _site/index.html _site/404.html
```

---

## 2. Creación y configuración del bucket en AWS S3

Desde la consola web de **Amazon S3**, realizamos los siguientes pasos:

### 2.1. Creación del bucket

1. Accedemos a **Amazon S3 → Buckets → Crear bucket**.
2. Indicamos el nombre único global del bucket:
   ```text
   iaw-actividad21-1b-jimenezsimon
   ```
3. Seleccionamos la región de trabajo: **EE. UU. Este (Norte de Virginia) `us-east-1`**.

### 2.2. Desactivación del bloqueo de acceso público

1. Dentro del bucket recién creado, abrimos la pestaña **Permisos**.
2. En el apartado **Bloquear acceso público (configuración del bucket)**, pulsamos **Editar**.
3. Desmarcamos la casilla **Bloquear todo el acceso público**, guardamos los cambios y confirmamos el aviso de seguridad.

### 2.3. Habilitación del alojamiento de sitios web estáticos

1. Abrimos la pestaña **Propiedades** y bajamos hasta **Alojamiento de sitios web estáticos**.
2. Pulsamos **Editar** y seleccionamos **Habilitar**.
3. Configuramos los siguientes parámetros:
   - **Tipo de alojamiento:** Alojamiento de un sitio web estático.
   - **Documento de índice:** `index.html`
   - **Documento de error:** `404.html`
4. Guardamos los cambios. En esta misma sección aparecerá el **Punto de enlace de sitio web del bucket**:

```text
http://iaw-actividad21-1b-jimenezsimon.s3-website-us-east-1.amazonaws.com
```

### 2.4. Política de lectura pública del bucket

Aunque el bloqueo de acceso público esté desactivado, los objetos siguen siendo privados por defecto hasta que concedemos permiso explícito de lectura. En **Permisos → Política de bucket → Editar**, pegamos la siguiente política JSON:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "LecturaPublica",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::iaw-actividad21-1b-jimenezsimon/*"
        }
    ]
}
```

| Campo | Función |
| :--- | :--- |
| `"Effect": "Allow"` | Autoriza explícitamente la acción definida. |
| `"Principal": "*"` | Aplica el permiso a cualquier usuario o visitante anónimo en Internet. |
| `"Action": "s3:GetObject"` | Permite únicamente la lectura/descarga de objetos (sin permisos de escritura ni borrado). |
| `"Resource": "arn:aws:s3:::iaw-actividad21-1b-jimenezsimon/*"` | Aplica la regla a todos los archivos y subcarpetas contenidos dentro del bucket. |

---

## 3. Primera subida mediante la consola web

1. Accedemos a la pestaña **Objetos** del bucket y pulsamos **Cargar**.
2. Arrastramos **todo el contenido interno de la carpeta `_site/`** (archivos `index.html`, `404.html`, `feed.xml` y carpetas `assets/`, `about/`, `contacto/`, etc.).

!!! warning "No subir la carpeta `_site` como directorio"
    Es fundamental subir el **contenido** de `_site/` y no la carpeta `_site` en sí, para que `index.html` y `404.html` queden directamente en la raíz del bucket.

3. Pulsamos **Cargar** y esperamos a que finalice la transferencia.

### Verificación en el navegador

Abrimos el punto de enlace web del bucket en el navegador (`http://iaw-actividad21-1b-jimenezsimon.s3-website-us-east-1.amazonaws.com`) y comprobamos:

- **Portada (`/`):** carga del tema *Minima*, estilos CSS y listado de entradas del blog.
- **Publicaciones (posts):** acceso correcto a entradas como *¿De qué va el módulo?*, *Tarea 1A* y *Tarea 1B*, verificando texto e imágenes.
- **Páginas internas:** navegación correcta a `/about/` (con la imagen de perfil) y `/contacto/`.
- **Error 404:** acceso a una ruta inexistente (por ejemplo, `/noexiste`), verificando que S3 sirve automáticamente nuestro documento `404.html`.

---

## 4. Actualización mediante AWS CLI (opcional)

Para agilizar futuras actualizaciones sin tener que subir archivos manualmente desde la consola web, podemos utilizar **AWS CLI** una vez instalado y configurado con nuestras credenciales (`aws configure` o variables de sesión del laboratorio AWS Academy).

1. Realizamos un cambio visible en una entrada dentro de `_posts/`.
2. Recompilamos el sitio en local:
   ```bash
   bundle exec jekyll build
   ```
3. Sincronizamos la carpeta `_site/` con el bucket S3:
   ```bash
   aws s3 sync _site/ s3://iaw-actividad21-1b-jimenezsimon --delete
   ```

La opción `--delete` garantiza que cualquier archivo antiguo eliminado en local también se borre del bucket, evitando residuos de compilaciones anteriores.

Por último, si queremos volver a trabajar con el despliegue de GitHub Pages en el repositorio local, restauramos la copia de seguridad original:

```bash
mv _config.yml.bak _config.yml
```
