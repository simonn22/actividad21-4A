# Ejercicio 4B: Documentación MkDocs en Amazon S3

!!! info "Modificación respecto al enunciado original"
    Siguiendo las instrucciones del profesor, este ejercicio se ha realizado publicando la documentación generada con **MkDocs** en un **bucket público de Amazon S3** (igual que en el Ejercicio 1B), en lugar de utilizar **AWS Amplify**.

## Objetivo

Compilar el sitio web de documentación creado en el **Ejercicio 4A** (`actividad21-4A`, generado con **MkDocs** y el tema **Material for MkDocs**) y desplegarlo en un bucket público de **Amazon S3** configurado para alojamiento de sitios web estáticos.

De este modo, la misma documentación queda disponible de forma independiente tanto en GitHub Pages y Cloudflare Pages (Ejercicio 4A) como en Amazon S3 (Ejercicio 4B).

---

## 1. Compilación de la documentación con MkDocs

### 1.1. Activación del entorno virtual

En la máquina donde tenemos instalado Python y el entorno virtual del proyecto `actividad21-4A`, activamos el entorno:

```bash
cd actividad21-4A
source bin/activate
```

### 1.2. Ajuste de `site_url` en `mkdocs.yml`

En `mkdocs.yml`, la clave `site_url` apunta originalmente a la dirección de GitHub Pages (`https://simonn22.github.io/actividad21-4A/`). Antes de compilar para Amazon S3, la adaptamos al punto de enlace web del bucket (o la dejamos vacía si queremos que las rutas sean relativas):

```yaml
site_name: Documentación Actividad 2.1 - IAW
site_description: Documentación de despliegues estáticos en AWS (1B, 2B, 3B y 4B)
site_author: Simón Jiménez
site_url: http://iaw-actividad21-4b-jimenezsimon.s3-website-us-east-1.amazonaws.com/
```

### 1.3. Generación del sitio estático

Compilamos la documentación con la opción `--clean` para eliminar cualquier archivo residual de compilaciones anteriores:

```bash
mkdocs build --clean
```

MkDocs genera todo el sitio estático dentro del directorio `site/`. Comprobamos que existen el índice principal, la página de error `404.html`, las imágenes y los directorios correspondientes a cada apartado:

```bash
ls -la site/
```

La estructura generada incluye:

- `site/index.html` (portada de la documentación)
- `site/404.html` (página de error generada por Material for MkDocs)
- `site/ejercicio1B/index.html`
- `site/ejercicio2B/index.html`
- `site/ejercicio3B/index.html`
- `site/ejercicio4B/index.html`
- `site/img/` (capturas de pantalla)
- `site/assets/` y `site/search/` (hojas de estilo, JavaScript e índice del buscador)

---

## 2. Creación y configuración del bucket público en AWS S3

### 2.1. Creación del bucket

1. Accedemos a la consola de **Amazon S3 → Buckets → Crear bucket**.
2. Asignamos el nombre único siguiendo la nomenclatura de la actividad:
   ```text
   iaw-actividad21-4b-jimenezsimon
   ```
3. Seleccionamos la región **`us-east-1`**.

### 2.2. Desactivación del bloqueo de acceso público

1. Entramos en el bucket y abrimos la pestaña **Permisos**.
2. En **Bloquear acceso público (configuración del bucket)**, pulsamos **Editar**, desmarcamos **Bloquear todo el acceso público** y confirmamos la advertencia.

### 2.3. Habilitación del alojamiento de sitios web estáticos

1. En la pestaña **Propiedades → Alojamiento de sitios web estáticos**, pulsamos **Editar** y elegimos **Habilitar**.
2. Configuramos:
   - **Documento de índice:** `index.html`
   - **Documento de error:** `404.html`
3. Guardamos los cambios y anotamos el punto de enlace web del bucket:

```text
http://iaw-actividad21-4b-jimenezsimon.s3-website-us-east-1.amazonaws.com
```

### 2.4. Política de lectura pública

En **Permisos → Política de bucket → Editar**, pegamos la política JSON que permite a cualquier usuario descargar los archivos del sitio web:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "LecturaPublica",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::iaw-actividad21-4b-jimenezsimon/*"
        }
    ]
}
```

---

## 3. Subida de la documentación al bucket S3

Podemos publicar el contenido compilado de `site/` mediante la consola web o desde la terminal con AWS CLI:

### Opción A: Subida desde la consola web de AWS

1. Abrimos la pestaña **Objetos** del bucket `iaw-actividad21-4b-jimenezsimon` y pulsamos **Cargar**.
2. Arrastramos **todo el contenido interno de la carpeta `site/`** (sin incluir la carpeta padre `site/`), asegurándonos de que `index.html` y `404.html` queden en la raíz del bucket.
3. Pulsamos **Cargar** para completar la subida.

### Opción B: Sincronización mediante AWS CLI

Desde el directorio del proyecto `actividad21-4A`, ejecutamos:

```bash
aws s3 sync site/ s3://iaw-actividad21-4b-jimenezsimon --delete
```

---

## 4. Comprobación del despliegue y flujo de actualización

### Verificación en el navegador

Accedemos al punto de enlace web estático del bucket:

```text
http://iaw-actividad21-4b-jimenezsimon.s3-website-us-east-1.amazonaws.com
```

Comprobamos los siguientes elementos:

- **Página de inicio:** correcta visualización de la portada y la tabla resumen de despliegues.
- **Navegación por pestañas:** acceso funcional a *Ejercicio 1B*, *Ejercicio 2B*, *Ejercicio 3B* y *Ejercicio 4B*.
- **Recursos e imágenes:** carga correcta de los estilos de *Material for MkDocs*, las capturas de pantalla (`img/*.png`), el cambio entre tema claro y oscuro y el buscador integrado.
- **Página de error 404:** al acceder a una URL inexistente (por ejemplo, `/pagina-inexistente`), S3 muestra el documento `404.html` de MkDocs.

### Actualización de la documentación

Cada vez que modifiquemos o ampliemos cualquier archivo Markdown dentro de `docs/`:

1. Recompilamos el sitio estático:
   ```bash
   mkdocs build --clean
   ```
2. Volvemos a subir el contenido de `site/` desde la consola o sincronizamos mediante AWS CLI:
   ```bash
   aws s3 sync site/ s3://iaw-actividad21-4b-jimenezsimon --delete
   ```

!!! note "Limitación de S3 estático y papel de CloudFront"
    El punto de enlace de alojamiento web estático de Amazon S3 funciona únicamente sobre **HTTP** (sin cifrado TLS/HTTPS) y sirve los archivos directamente desde la región donde reside el bucket (`us-east-1`). En un entorno de producción, para habilitar **HTTPS** y distribución global con caché en ubicaciones de borde (CDN), se colocaría una distribución de **Amazon CloudFront** delante del bucket configurando el endpoint web de S3 como origen (*solo HTTP*) y la política del visor en *Redirigir HTTP a HTTPS*.
