# Web pública de Bertha (bertha.uy)

Sitio estático: HTML + CSS, sin build. Se publica como **Worker de Cloudflare** (solo archivos estáticos), llamado `bertha`.

```
public/              lo que se publica
  index.html         página única (inicio, qué hacemos, menú, mayoristas, visitanos)
  estilos.css        estilos (paleta oliva, Poppins)
  404.html           página de error
  img/               fotos, logo e íconos (optimizados para web)
  _headers           cabeceras de seguridad y caché
  robots.txt, sitemap.xml, site.webmanifest, favicon.*
wrangler.jsonc       configuración del Worker (carpeta public/, página 404 propia)
```

## Publicación

El Worker `bertha` está conectado a este repo: cada push a `main` se publica solo, sin pasos manuales.

Dominio (pendiente):
1. Agregar `bertha.uy` a Cloudflare y cambiar los DNS en el registrador. **Antes**, verificar que estén copiados los registros de correo de Zoho (MX, SPF, DKIM, DMARC).
2. En el Worker `bertha` → **Settings → Domains & Routes → Add → Custom domain**: `bertha.uy` y `www.bertha.uy`.
3. `bertha.com.uy`: agregarlo a Cloudflare y crear una regla de redirección 301 a `https://bertha.uy`.

## Cómo actualizar

- **Precios y productos del menú:** en `public/index.html`, sección `id="menu"`; cada producto es una línea `<li>`. Las pestañas son Café, Otras bebidas, Salado y Dulce.
- **Horarios:** en `public/index.html` están en cuatro lugares: la tabla de Visitanos, el pie, el bloque `application/ld+json` y la constante `HORARIO` del script del final (la que maneja el cartel "Abierto / Cerrado").
- **Cambios de diseño (`estilos.css`):** subir el número de `?v=` en el `<link>` de `index.html` y `404.html`, así los celulares descargan la versión nueva.
- **Fotos nuevas:** guardar en `public/img/` en `.webp` y `.jpg`, de 800 y 1200 px de ancho.

## Pendiente

- Número de WhatsApp para mayoristas (hoy el botón abre un mensaje por Instagram).
- Domingos: confirmar si abren (hoy el cartel dice "Cerrado" los domingos).
- Más fotos (local, café, buns).

## Marca (desde 19/12/2026)

Logo «Bertha · Pan y Café»: `img/logo.svg` (fondo claro), `img/logo-claro.svg` (fondo oscuro) y `img/taza.svg` (solo la taza, para portada, encabezado e íconos).
Colores: marrón `#46190A`, trigo `#D1AC7C`, crema `#F7F1E7`. Criterio (Agustín 19/12): fondos claros (crema, trigo claro `#EFE1CB`) y letras oscuras; el marrón va en textos y el logo, no como fondo de bloques ni botones (los botones van en trigo con letra marrón). En `estilos.css` las variables conservan los nombres viejos (`--oliva-osc` = marrón, `--salvia` = crema).
