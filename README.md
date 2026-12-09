<p align="center">
  <img src="assets/banner.jpg" alt="Mi portfolio: Web personal en 3D" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/En%20producci%C3%B3n-F5C518?style=for-the-badge" alt="En producción">
  <a href="https://portfolio-miguellcruzz.vercel.app"><img src="https://img.shields.io/badge/Ver%20la%20web-F5C518?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ver la web"></a>
</p>

<p align="center">
  <a href="#para-qué-sirve">Para qué sirve</a> ·
  <a href="#en-vídeo">En vídeo</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#cómo-está-organizado">Organización</a> ·
  <a href="#lenguajes-y-tecnologías">Tecnologías</a> ·
  <a href="#cómo-se-trabaja">Cómo se trabaja</a> ·
  <a href="#capturas">Capturas</a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Mi portfolio es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Mi portfolio en el escritorio" width="94%">
</p>

## Qué es

**Mi portfolio** · Web personal en 3D. Mi cara que se convierte en Batman con un líquido que sigue al ratón, un teclado 3D con mis herramientas y mi trayectoria como un git log.

<table>
  <tr><td><b>Mi papel</b></td><td>Diseño y desarrollo</td></tr>
  <tr><td><b>Cuándo</b></td><td>Noviembre 2026</td></tr>
  <tr><td><b>Contexto</b></td><td>Comercio Electrónico · UCLM</td></tr>
  <tr><td><b>Estado</b></td><td>En producción</td></tr>
</table>

### El problema

Un portfolio más con una lista de tecnologías no se recuerda. Quería una web que enseñara lo que sé hacer solo con usarla, y que tuviera mi personalidad: de día estudio y de noche programo.

## Para qué sirve

| Quién | Qué hace con él |
| --- | --- |
| **Quien me quiera conocer** | Ve quién soy, mis proyectos con su página propia, mis herramientas y mi trayectoria, y descarga mi CV. |
| **Las empresas** | Encuentran en una sola web lo que sé hacer, en español y en inglés, con enlaces a cada proyecto. |

## En vídeo

<p align="center">
  <img src="assets/recorrido.gif" alt="Recorrido por Mi portfolio" width="92%">
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Portfolio-3D/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

## Qué hice

- **La portada:** mi cabeza en 2,5D con un mapa de profundidad, y una simulación de fluidos en GLSL que destapa la máscara por donde pasa el ratón.
- **Las fotos:** recorte del fondo, alineado de la máscara por los ojos y mapa de profundidad con modelos de IA en local, en Python.
- **El teclado:** las teclas modeladas en Blender con un script y montadas en Three.js, con el logo de cada herramienta y sus pulsaciones.
- **Todo rápido:** cada escena 3D se carga solo cuando hace falta, y solo se dibuja cuando algo se mueve.

## Arquitectura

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

## Cómo está organizado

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

## Lenguajes y tecnologías

<p align="center"><img src="assets/lenguajes.png" alt="Reparto de lenguajes del código" width="100%"></p>

<sub>El CSS está escrito a mano, sin librería de componentes; Python prepara las fotos y genera el CV.</sub>

| | |
| --- | --- |
| **Web** | React 19, TypeScript y Vite; CSS escrito a mano |
| **3D y gráficos** | Three.js con sombreadores GLSL propios, simulación de tela y teclado 3D montado en el navegador |
| **Modelado** | Blender, con scripts en Python para las teclas y la Batcueva |
| **Imágenes con IA en local** | Python con rembg, OpenCV, Pillow y Depth Anything V2 |
| **Publicación** | Vercel, con sitemap, robots.txt y etiquetas de SEO |

<p>
  <img src="https://img.shields.io/badge/React-0B0B0D?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-0B0B0D?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-0B0B0D?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Three.js-0B0B0D?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/WebGL-0B0B0D?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL">
  <img src="https://img.shields.io/badge/GLSL-0B0B0D?style=for-the-badge&logo=opengl&logoColor=white" alt="GLSL">
  <img src="https://img.shields.io/badge/Blender-0B0B0D?style=for-the-badge&logo=blender&logoColor=white" alt="Blender">
  <img src="https://img.shields.io/badge/Python-0B0B0D?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Vercel-0B0B0D?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
</p>

## Cómo se trabaja

- **Todo el contenido sale de `data/`:** cambiar un proyecto o una herramienta no obliga a tocar componentes.
- **Las fotos se preparan con un script,** siempre igual: recorte, alineado y profundidad.
- **El CV se genera solo** desde el mismo script, en Word y en PDF, en los dos idiomas.
- **Cada efecto se midió** en un portátil normal y se recortó hasta que no afectaba al rendimiento.

## En cifras

<table>
  <tr>
    <td align="center" width="33%"><h1>3</h1><sub>escenas WebGL: la portada, el fondo y el teclado</sub></td>
    <td align="center" width="33%"><h1>56</h1><sub>herramientas, cada una en su tecla</sub></td>
    <td align="center" width="33%"><h1>2</h1><sub>idiomas, con su CV en cada uno</sub></td>
  </tr>
</table>

## Capturas

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="La portada: la firma, mi cara y quién soy"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Sobre mí: el teclado aterriza junto al título"></td></tr>
  <tr><td align="center"><sub>La portada: la firma, mi cara y quién soy</sub></td><td align="center"><sub>Sobre mí: el teclado aterriza junto al título</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="El teclado 3D de herramientas, con la ficha de la tecla elegida"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Los proyectos, en los monitores de la Batcueva"></td></tr>
  <tr><td align="center"><sub>El teclado 3D de herramientas, con la ficha de la tecla elegida</sub></td><td align="center"><sub>Los proyectos, en los monitores de la Batcueva</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="La trayectoria como un git log"></td></tr>
  <tr><td align="center"><sub>La trayectoria como un git log</sub></td></tr>
</table>

## Lo que aprendí

> Una web creativa también tiene que ir fluida en un portátil normal: cada efecto lo medí y lo recorté hasta que dejó de notarse en el rendimiento.

## Licencia

© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).

**Créditos:** Batman en 3D de la Batcueva: [CVRxEarth](https://sketchfab.com/models/33ca17095d3148218958b8f39c8efe64) (Sketchfab).

---

<p align="center">
  <a href="https://portfolio-miguellcruzz.vercel.app"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><b>LinkedIn</b></a> ·
  <a href="https://github.com/MiguellCruzz"><b>GitHub</b></a> ·
  <a href="mailto:miguel.digitaltech.ai@gmail.com"><b>Correo</b></a>
  <br><sub>Hecho por Miguel Cruz Ureña · Ingeniería Informática (Tecnologías de la Información), UCLM</sub>
</p>
