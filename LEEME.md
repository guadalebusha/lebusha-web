# web-publicada

Lo que se sube a GitHub Pages. **No se edita a mano**: es una copia de
`app/dist`, que sale de `npm run build`.

Para publicar un cambio, desde `landing/fiscal-internacional/`:

    bash publicar.sh "lo que cambia"

Eso reconstruye, copia aquí, hace el commit y lo sube. GitHub Pages lo
republica solo en uno o dos minutos.

## Qué hay aquí que no sale del build

- `CNAME` — el dominio. **Si este archivo desaparece, lebusha.com deja de
  apuntar al sitio.** GitHub lo lee de aquí.
- `.nojekyll` — le dice a GitHub que no pase el sitio por Jekyll. Sin él,
  Jekyll se come cualquier carpeta o archivo que empiece por guión bajo.

## Lo que se pierde al salir de Netlify

`_headers` sigue aquí porque el build lo genera, pero **GitHub Pages lo
ignora**. Dos consecuencias, las dos menores:

- `robots.txt` y `llms.txt` se sirven sin `charset=utf-8`. Las directivas son
  ASCII y los rastreadores las leen igual; lo único que se ve raro son las
  tildes de los comentarios, si alguien abre el archivo a leerlo.
- `vsl.mp4` pierde el `Cache-Control` de un año. GitHub Pages cachea diez
  minutos, así que quien vuelva se vuelve a bajar el vídeo.
