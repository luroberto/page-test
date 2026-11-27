# Lu's Test

Página estática mínima para probar embeds de webchats localmente.

## Levantarla

Desde esta carpeta:

```bash
python3 -m http.server 8000
```

Luego abrí <http://localhost:8000>.

El `src` del embed debe apuntar al Runtime del ambiente que se quiera probar.
En local se usa `http://127.0.0.1:4173/webchat.js`; en un sitio publicado debe
reemplazarse por la URL HTTPS del Runtime interno o público.
