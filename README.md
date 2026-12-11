<p align="center">
  <img src="assets/banner.jpg" alt="Mi portfolio: Web personal en 3D" width="100%">
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-estado-oscuro.png"><img src="assets/ui-estado-claro.png" alt="Estado: En producción" height="44"></picture>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-web-oscuro.png"><img src="assets/ui-boton-web-claro.png" alt="Ver la web" height="44"></picture></a>
&nbsp;
<a href="https://miguellcruzz.github.io/Escaparate-Portfolio-3D/assets/recorrido.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-video-oscuro.png"><img src="assets/ui-boton-video-claro.png" alt="Ver el vídeo" height="44"></picture></a>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-oscuro.png"><img src="assets/ui-boton-portfolio-claro.png" alt="Portfolio" height="44"></picture></a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Mi portfolio es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Mi portfolio en el escritorio" width="100%">
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-que-oscuro.png"><img src="assets/ui-titulo-que-claro.png" alt="Qué es" width="100%"></picture>

**Mi portfolio** · Web personal en 3D. Mi cara que se convierte en Batman con un líquido que sigue al ratón, un teclado 3D con mis herramientas y mi trayectoria como un git log.

<img src="assets/ui-ficha.png" alt="Mi papel: Diseño y desarrollo. Cuándo: Noviembre 2026. Contexto: Comercio Electrónico · UCLM. Estado: En producción." width="100%">

**El problema.** Un portfolio más con una lista de tecnologías no se recuerda. Quería una web que enseñara lo que sé hacer solo con usarla, y que tuviera mi personalidad: de día estudio y de noche programo.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-para-oscuro.png"><img src="assets/ui-titulo-para-claro.png" alt="Para qué sirve" width="100%"></picture>

<img src="assets/ui-para-que.png" alt="Quien me quiera conocer: Ve quién soy, mis proyectos con su página propia, mis herramientas y mi trayectoria, y descarga mi CV. Las empresas: Encuentran en una sola web lo que sé hacer, en español y en inglés, con enlaces a cada proyecto." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-video-oscuro.png"><img src="assets/ui-titulo-video-claro.png" alt="En vídeo" width="100%"></picture>

<p align="center">
  <a href="https://miguellcruzz.github.io/Escaparate-Portfolio-3D/assets/recorrido.mp4"><img src="assets/recorrido.gif" alt="Recorrido por Mi portfolio" width="100%"></a>
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Portfolio-3D/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-hice-oscuro.png"><img src="assets/ui-titulo-hice-claro.png" alt="Qué hice" width="100%"></picture>

- **La portada:** mi cabeza en 2,5D con un mapa de profundidad, y una simulación de fluidos en GLSL que destapa la máscara por donde pasa el ratón.
- **Las fotos:** recorte del fondo, alineado de la máscara por los ojos y mapa de profundidad con modelos de IA en local, en Python.
- **El teclado:** las teclas modeladas en Blender con un script y montadas en Three.js, con el logo de cada herramienta y sus pulsaciones.
- **Todo rápido:** cada escena 3D se carga solo cuando hace falta, y solo se dibuja cuando algo se mueve.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-arq-oscuro.png"><img src="assets/ui-titulo-arq-claro.png" alt="Arquitectura" width="100%"></picture>

```mermaid
flowchart LR
    PY["Python<br/>recorte y profundidad"] --> IMG["Imágenes<br/>de la portada"]
    BL["Blender<br/>modelos y renders"] --> MOD["Teclado y Batcueva"]
    IMG & MOD --> W["Web React + Vite<br/>ES / EN · Vercel"]
    W --> S1["Portada 2,5D<br/>fluido en GLSL"]
    W --> S2["Fondo<br/>animado"]
    W --> S3["Teclado 3D<br/>Three.js"]
```

- **Las imágenes se preparan antes,** en mi ordenador: un script en Python recorta el fondo y calcula la profundidad con un modelo de IA.
- **El 3D sale de Blender:** el teclado y la Batcueva se modelan con scripts y se montan en el navegador con Three.js.
- **Tres escenas WebGL independientes** que se cargan solo cuando aparecen en pantalla.
- **Sin gastar batería:** cada escena deja de dibujar cuando nada se mueve.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-org-oscuro.png"><img src="assets/ui-titulo-org-claro.png" alt="Cómo está organizado" width="100%"></picture>

```text
src/
  hero/          la portada: foto en 2,5D y el líquido que destapa la máscara
  batcueva/      la escena 3D de los proyectos
  teclado/       el teclado 3D de herramientas y qué va en cada tecla
  pages/         una página por proyecto
  data/          perfil, proyectos, herramientas y trayectoria, en un solo sitio
  components/    secciones comunes
scripts/         preparar las fotos, modelar las teclas, colorear el fondo y generar el CV
cv/              plantilla del CV en español e inglés
public/          imágenes, modelos 3D y los CV en PDF
```

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-tec-oscuro.png"><img src="assets/ui-titulo-tec-claro.png" alt="Tecnologías" width="100%"></picture>

<img src="assets/lenguajes.png" alt="Lenguajes del código: TypeScript 62,8 %, CSS 26,0 %, Python 9,2 %, JavaScript 1,4 %, Otros 0,6 %" width="100%">

<sub>El CSS está escrito a mano, sin librería de componentes; Python prepara las fotos y genera el CV.</sub>

<img src="assets/ui-tecnologias.png" alt="Con qué está hecho: React, TypeScript, Vite, Three.js, WebGL, GLSL, Blender, Python, Vercel. Web: React 19, TypeScript y Vite; CSS escrito a mano. 3D y gráficos: Three.js con sombreadores GLSL propios, simulación de tela y teclado 3D montado en el navegador. Modelado: Blender, con scripts en Python para las teclas y la Batcueva. Imágenes con IA en local: Python con rembg, OpenCV, Pillow y Depth Anything V2. Publicación: Vercel, con sitemap, robots.txt y etiquetas de SEO." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-trabajo-oscuro.png"><img src="assets/ui-titulo-trabajo-claro.png" alt="Cómo se trabaja" width="100%"></picture>

- **Todo el contenido sale de `data/`:** cambiar un proyecto o una herramienta no obliga a tocar componentes.
- **Las fotos se preparan con un script,** siempre igual: recorte, alineado y profundidad.
- **El CV se genera solo** desde el mismo script, en Word y en PDF, en los dos idiomas.
- **Cada efecto se midió** en un portátil normal y se recortó hasta que no afectaba al rendimiento.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-cifras-oscuro.png"><img src="assets/ui-titulo-cifras-claro.png" alt="En cifras" width="100%"></picture>

<img src="assets/ui-cifras.png" alt="3 escenas WebGL: la portada, el fondo y el teclado · 56 herramientas, cada una en su tecla · 2 idiomas, con su CV en cada uno" width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-capturas-oscuro.png"><img src="assets/ui-titulo-capturas-claro.png" alt="Capturas" width="100%"></picture>

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="La portada: la firma, mi cara y quién soy"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Sobre mí: el teclado aterriza junto al título"></td></tr>
  <tr><td align="center"><sub>La portada: la firma, mi cara y quién soy</sub></td><td align="center"><sub>Sobre mí: el teclado aterriza junto al título</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="El teclado 3D de herramientas, con la ficha de la tecla elegida"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Los proyectos, en los monitores de la Batcueva"></td></tr>
  <tr><td align="center"><sub>El teclado 3D de herramientas, con la ficha de la tecla elegida</sub></td><td align="center"><sub>Los proyectos, en los monitores de la Batcueva</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="La trayectoria como un git log"></td><td width="50%"><a href="https://miguellcruzz.github.io/Escaparate-Portfolio-3D/assets/recorrido.mp4"><img src="assets/ui-video.jpg" alt="El recorrido completo, en vídeo"></a></td></tr>
  <tr><td align="center"><sub>La trayectoria como un git log</sub></td><td align="center"><sub>El recorrido completo, en vídeo</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-aprendi-oscuro.png"><img src="assets/ui-titulo-aprendi-claro.png" alt="Lo que aprendí" width="100%"></picture>

<img src="assets/ui-aprendi.png" alt="Lo que aprendí: Una web creativa también tiene que ir fluida en un portátil normal: cada efecto lo medí y lo recorté hasta que dejó de notarse en el rendimiento." width="100%">

<br>

<a href="https://portfolio-miguellcruzz.vercel.app"><img src="assets/ui-pie.png" alt="Miguel Cruz · Escaparate de Mi portfolio · miguel.digitaltech.ai@gmail.com" width="100%"></a>

<p align="center">
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-lleno-oscuro.png"><img src="assets/ui-boton-portfolio-lleno-claro.png" alt="Portfolio" height="44"></picture></a>
&nbsp;
<a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-linkedin-oscuro.png"><img src="assets/ui-boton-linkedin-claro.png" alt="LinkedIn" height="44"></picture></a>
&nbsp;
<a href="https://github.com/MiguellCruzz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-github-oscuro.png"><img src="assets/ui-boton-github-claro.png" alt="GitHub" height="44"></picture></a>
&nbsp;
<a href="mailto:miguel.digitaltech.ai@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-correo-oscuro.png"><img src="assets/ui-boton-correo-claro.png" alt="Correo" height="44"></picture></a>
</p>

<div align="center">

<sub>© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE). **Créditos:** Batman en 3D de la Batcueva: [CVRxEarth](https://sketchfab.com/models/33ca17095d3148218958b8f39c8efe64) (Sketchfab).</sub>

</div>
