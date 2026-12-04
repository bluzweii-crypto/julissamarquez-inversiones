# Landing Page â€” Julissa Marrquez | Inversiones Inmobiliarias

Landing page estÃ¡tica para promocionar la masterclass presencial de 3 horas de Julissa MÃ¡rquez.

- **Fecha:** sÃ¡bado 5 de diciembre de 2026
- **Horario:** 5:00 p. m. a 8:00 p. m.
- **Lugar:** San Isidro, Lima
- **InversiÃ³n:** S/ 59
- **Reservas:** WhatsApp +51 994 613 551

## Estructura

```
landing-remates-judiciales-desde-cero/
â”œâ”€â”€ index.html   # PÃ¡gina completa (HTML + Tailwind CDN + estilos)
â”œâ”€â”€ README.md
â”œâ”€â”€ DOCUMENTACION.md
â”œâ”€â”€ img/
â”‚   â”œâ”€â”€ julissa-marquez.jpg       # Foto original (alta resoluciÃ³n)
â”‚   â”œâ”€â”€ julissa-marquez-web.jpg   # Retrato optimizado para la biografÃ­a
â”‚   â”œâ”€â”€ julissa-marquez-hero.jpg  # Foto principal del hero
â”‚   â”œâ”€â”€ trova-respaldo.jpg        # Imagen de respaldo de Trova
â”‚   â”œâ”€â”€ logo-julissa.jpeg         # Marca personal (footer)
â”‚   â”œâ”€â”€ logo-julissa-blanco.png   # Logo blanco (marcas de agua)
â”‚   â”œâ”€â”€ logo-trova.jpeg           # Logo Trova en JPEG
â”‚   â”œâ”€â”€ logo-trova-blanco.png     # Logo Trova blanco
â”‚   â””â”€â”€ experiencia/              # 12 fotos de experiencia (optimizadas)
â””â”€â”€ ...
```

No hay framework ni build: es un Ãºnico `index.html` que usa Tailwind CSS vÃ­a CDN. Se puede abrir directamente en el navegador o publicar en cualquier hosting estÃ¡tico.

## Ver la pÃ¡gina en local

1. Abre el Explorador de archivos.
2. Ve a esta carpeta.
3. Haz doble clic en `index.html`.

TambiÃ©n puedes usar VS Code + Live Server para recargar automÃ¡ticamente al editar.

## PublicaciÃ³n

El proyecto estÃ¡ desplegado en Vercel:

https://julissamarquez-inversiones.vercel.app/

El repositorio de GitHub es:

https://github.com/bluzweii-crypto/julissamarquez-inversiones

Si Vercel estÃ¡ conectado al repositorio, cada push a `main` genera un despliegue de producciÃ³n. Para revisar cambios sin publicarlos, usa una rama distinta o un deploy de preview.

## Datos que puedes editar en `index.html`

| Dato | Buscar |
| --- | --- |
| TÃ­tulo | `Julissa MÃ¡rquez \| Inversiones Inmobiliarias` |
| NÃºmero de WhatsApp | `51994613551` |
| Precio | `S/ 59` |
| Fecha y horario | `5 de diciembre de 2026`, `5:00 p. m.` |
| Lugar | `San Isidro, Lima` |
| Foto de Julissa | `img/julissa-marquez-hero.jpg` (hero), `img/julissa-marquez-web.jpg` (biografÃ­a) |
| Logos | `img/logo-julissa.jpeg`, `img/logo-julissa-blanco.png`, `img/logo-trova-blanco.png` |
| Colores de marca | `:root` en el `<style>` (`--brand`, `--gold`, `--gray`, `--wa`) |

## Identidad visual

- Verde petrÃ³leo `#043B3E`
- Verde profundo `#012023`
- Verde medio `#0A5B5E`
- Dorado `#D5B36A`
- Dorado claro `#E8D7B2`
- Blanco `#FFFFFF`
- Gris claro `#F2F7F5`
- Verde WhatsApp `#16845B`

TipografÃ­as: Cormorant Garamond (tÃ­tulos) e Inter (texto).

## Notas de contenido

- La pÃ¡gina no incluye mÃ³dulos, lecciones, clases grabadas ni formularios.
- La secciÃ³n de experiencia usa un carrusel con las 12 fotos: 3 por vista en escritorio, 2 en tablet y 1 en celular.
- Toda la conversiÃ³n se hace por WhatsApp.
- No se incluyen testimonios ni resultados inventados.
