# Vistas 3D

Modelos 3D que se abren en el navegador del celular (Chrome o Safari) y se giran con el dedo, sin instalar nada.
Se publican con GitHub Pages: **https://marcosuribeimpdali-code.github.io/vistas-3d/**

| Vista | Link para mandar |
|---|---|
| Paredón de ladrillos | https://marcosuribeimpdali-code.github.io/vistas-3d/paredon-ladrillos/ |

Cada página puede traer su video al lado (`video.mp4`, liviano, de menos de ~16 MB): se abre con el botón
«Video» de la página.

## Ojo: este repositorio es público

Todo lo que se sube acá lo puede ver cualquiera, aunque las páginas llevan `noindex` para que no aparezcan en
Google. **No subir** planos, direcciones, nombres de clientes ni nada confidencial: solo la vista que se quiere
mostrar.

## Cómo se agrega una vista

1. Una carpeta nueva con su `index.html` (y lo que necesite: datos, imágenes).
2. Una ficha más en `index.html` (la portada) y una fila en la tabla de arriba.
3. `git push`: GitHub Pages la publica sola en uno o dos minutos.

El código que arma cada vista vive en el repositorio privado de prácticas 3D (por ejemplo, el paredón sale de
`11-paredon-ladrillos`: `scripts/escena.py` exporta los ladrillos y `scripts/publicar_web.py` copia la página acá).
