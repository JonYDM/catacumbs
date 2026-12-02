# catacumbs

Manual técnico y presentación de defensa de **As Above, So Below: Descenso**, un survival horror en primera persona hecho en Unity 6 con URP (Cambar Solutions).

Sitio estático, sin build:

- `index.html`: cómo funciona el código, módulo por módulo, con desplegables de "Cómo funciona" (pasos y parámetros) y el código real.
- `contexto.html`: historia, niveles, enemigos, ficha técnica, números clave y lo que hay que tener en cuenta.
- `files/`: la presentación de apoyo en PDF y PPTX.
- `img/`: capturas del juego.

## Desplegar en Vercel

1. En vercel.com: **Add New → Project** e importa este repositorio.
2. Deja todo por defecto (Framework: Other, Root Directory: `./`) y pulsa **Deploy**.

`vercel.json` ya configura el sitio estático. Cada push a `main` vuelve a desplegarlo.

## Actualizar

El sitio se genera desde el código del juego, en el repositorio [Cambar-Solutions/CatacombsDescent](https://github.com/Cambar-Solutions/CatacombsDescent):

```
python tools\make-manual.py
```

Luego copia el contenido de `docs/manual/` a este repositorio y haz push.
