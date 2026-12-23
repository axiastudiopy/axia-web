# Web de AXIA Studio

Sitio estático: un solo `index.html` y la carpeta `img/`. No necesita instalar nada ni compilar.

## Estructura

```
index.html              Página en español: estilos, scripts y textos de los proyectos
en/index.html           La misma página en inglés (usa las fotos de ../img/)
img/marca/              Logo de AXIA y favicon
img/clientes/           Logos de la grilla "Marcas que confiaron en nosotros"
img/proyectos/<slug>/   Fotos de cada caso (una carpeta por proyecto)
netlify.toml            Configuración para Netlify (publica la raíz)
.nojekyll               Para que GitHub Pages sirva todos los archivos tal cual
```

## Publicar

**Netlify conectado a GitHub:** en Netlify, *Add new site → Import an existing project*, elegir este repositorio. No hay comando de build; la carpeta a publicar es la raíz (ya está en `netlify.toml`). Cada cambio que se sube a `main` se publica solo.

**GitHub Pages:** en el repositorio, *Settings → Pages → Build and deployment → Deploy from a branch*, rama `main`, carpeta `/ (root)`.

## Ver el sitio en la computadora

Desde esta carpeta:

```
python3 -m http.server 8000
```

y abrir http://localhost:8000

## Agregar o editar un proyecto

1. Crear la carpeta `img/proyectos/<slug>/` con las fotos (máximo 1800 px de lado, JPG).
2. En `index.html`, buscar `var PROYECTOS = [` y copiar el bloque de un proyecto parecido.
   Campos: `slug`, `titulo`, `bajada`, `sector`, `cliente`, `anio`, `servicios`, `resumen`,
   `portada`, `descripcion`, `galeria` (grupos de fotos con `src`, `w`, `h`, `texto`).
   Opcionales: `destacado` (aparece en la sección Sector salud), `bloques` (listas de texto,
   como en Recorrida) y `cta` (texto y mensaje de WhatsApp propios).
3. Los sectores disponibles están en `var SECTORES = {`. Si se agrega uno nuevo, el filtro aparece solo.

Cada caso se abre en `#p-<slug>`, por ejemplo `#p-recorrida`.

## Versión en inglés

`en/index.html` es una copia traducida, no se genera sola. Todo cambio de texto, proyecto o
estilo en `index.html` hay que repetirlo ahí, con estas diferencias:

- Las rutas de imágenes empiezan con `../img/`.
- Los miles van con coma (`1,500+`).
- Las palabras de `DISCIPLINAS` (`kw`) están en inglés y deben coincidir con `servicios`.
- `slug` y `sector` no se traducen.

## Reglas de contenido

- Los textos aprobados de los casos son los del portafolio anterior en Wix.
- Anuario PAIS: publicar solo fotos de personas adultas.
- Recorrida: no nombrar al cliente real; las capturas son de la demo "Planta Río Sur".
