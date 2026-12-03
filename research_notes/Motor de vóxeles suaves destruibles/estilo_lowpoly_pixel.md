# Estilo low-poly / pixel-art 3D sobre un grid de vóxeles editable (no cúbico)

> **Aviso metodológico (leer antes de usar estas notas).** En esta sesión el acceso de red directo (WebFetch) estuvo bloqueado para TODOS los hosts que se intentaron: `www.davidhol.land`, `davidholland.netlify.app`, `www.boristhebrave.com`, `zeux.io`, `arxiv.org`, `www.gamedeveloper.com`. Por tanto **ninguna página se leyó completa**: todos los "Cited Findings" proceden de resúmenes/fragmentos devueltos por el buscador web, que citan esas páginas. Son fiables como orientación, pero las cifras y matices deben verificarse contra la fuente primaria antes de publicarlas como hechos firmes. Lo que procede de conocimiento previo del investigador y NO pudo verificarse en la sesión está marcado explícitamente en "Inferences" o "Gaps", nunca en "Cited Findings". No se encontró nada publicado específicamente en 2026 salvo el paper de "texel splatting" (arXiv 2603.14587).

## 1. Enfoques para formas de vóxel no cúbicas con look dirigido por arte

### Takeaway
Hay dos familias viables sobre un grid editable: (1) extracción de isosuperficie (surface nets / dual contouring / marching cubes) con sombreado plano y deformación procedural de vértices, que es lo que hace Roblox en producción incluyendo móvil; y (2) "marching cubes con módulos modelados a mano" sobre el grid dual (Stålberg: Brick Block -> Bad North -> Townscaper), que da el look más dirigido por arte pero exige un tileset de hasta 256 casos (menos con simetrías). Para terreno destructible ambas funcionan porque la geometría se deriva localmente de los datos de esquina/celda y solo hay que re-mallar los chunks tocados.

### Cited Findings

**(a) Isosuperficie con sombreado plano**
- Las diapositivas de Arseny Kapoulkine (zeux) en SIGGRAPH 2020 sobre el terreno suave de Roblox describen un método dual "inspirado en Dual Contouring y Naive Surface Nets", con un vértice por celda y celdas vecinas unidas por quads; la posición del vértice sale de promediar los cruces de arista, y cada vértice toma un único material dominante a partir de la ocupación del grid. — [zeux, SIGGRAPH 2020 (PDF)](https://zeux.io/data/siggraph2020.pdf)
- En ese mismo sistema los materiales definen una deformación procedural de vértices: desplazamiento pseudoaleatorio y una opción de "cubificar" (tirar de los vértices hacia la forma de caja). Un resumen de búsqueda mencionó además "cuantizar posiciones a un grid", pero otro resumen de la misma fuente no pudo confirmarlo. — [zeux, SIGGRAPH 2020 (PDF)](https://zeux.io/data/siggraph2020.pdf)
- El proyecto Tuntenfisch/Voxels (dual contouring en GPU para terreno destructible en Unity) da a cada triángulo sus propios vértices para obtener una malla de sombreado plano, y usa un índice de material por vértice para consultar texturas. — [Tuntenfisch/Voxels](https://github.com/Tuntenfisch/Voxels)
- Para destructibilidad, un único mallado grande es un desperdicio al modificar una parte; se divide el mundo en chunks, y para que encajen sin costuras los chunks usan 17x17 vértices para una rejilla de 16x16 quads. — [Joris A., Destructible Large-Scale Voxel Planets using Surface Nets](https://jorisar.github.io/portfolio/posts/voxelplanets)
- El mismo autor advierte que un sistema de producción es una tarea grande y recomienda el motor de vóxeles de Zylann (Godot Voxel Tools) como alternativa existente. — [Joris A.](https://jorisar.github.io/portfolio/posts/voxelplanets)
- Existe un generador que combina octree con mallado surface nets multihilo y admite ediciones globales y a nivel de vóxel. — [jedjoud10/VoxelTerrainGenerator](https://www.github.com/jedjoud10/VoxelTerrainGenerator)
- La documentación de Godot Voxel Tools señala que con el mesher Transvoxel los vóxeles son "blobby" y no pueden representar cualquier forma. — [Voxel Tools, Smooth terrains](https://voxel-tools.readthedocs.io/en/latest/smooth_terrain/)
- Un proyecto universitario con marching cubes recalcula solo los chunks modificados tras la destrucción, porque recalcular toda la malla en cada edición sería costoso. — [Disertación A. Knight, Staffordshire](https://gradex.staffs.ac.uk/wp-content/uploads/2025/05/5301_Aiden-Knight-Dissertation-pdf.pdf)

**(b) Marching cubes con tilesets modelados a mano / grid dual / WFC**
- Según Game Developer, Stålberg construyó una herramienta "marcadamente similar a Marching Cubes" (Brick Block) para colocar tiles; los tiles pasaron a ser segmentos de esquina que se combinan con más facilidad para formar formas que encajan en las celdas, incluso en el grid irregular de Townscaper. — [Game Developer, How Townscaper Works](https://www.gamedeveloper.com/game-platforms/how-townscaper-works-a-story-four-games-in-the-making)
- Una reproducción de Townscaper por un tercero (hilo de @exppad) describe: marching cubes aplicado a un grid construido a partir de tiles hexagonales con aristas eliminadas al azar; módulos importados de Blender y etiquetados según qué vóxeles vecinos están llenos o vacíos; los módulos se deforman para ajustarse a las celdas irregulares. Es un relato de segunda mano, no una fuente oficial. — [Hilo de @exppad](https://threadreaderapp.com/thread/1261950965189672961.html)
- El tutorial de Sylves de Boris the Brave explica que se elige un tile por celda según los 4 valores booleanos de las esquinas del cuadrado, usando el grid dual para indexar esos valores; el código es genérico y funciona igual en 3D, donde marching cubes tiene 256 índices de tile posibles (2^8 estados de esquina). — [Boris the Brave, Sylves: Marching Squares](https://www.boristhebrave.com/docs/sylves/1/articles/tutorials/marching_squares.html)
- En 2D, marching squares requiere 16 tiles sin rotación; Boris the Brave señala que el grid dual aún obliga a dibujar bastantes tiles y propone "quarter-tile autotiling" (dividir cada celda en 4 en 2D, o en 8 sub-cubos en 3D, eligiendo cada octavo según la celda, 3 adyacentes y 4 más). — [Boris the Brave, Quarter-Tile Autotiling](https://www.boristhebrave.com/2023/05/31/quarter-tile-autotiling/)
- Stålberg presentó en la Everything Procedural Conference 2018 (Breda) cómo Wave Function Collapse ensambla las islas-diorama de Bad North a partir de tilesets hechos a mano. — [80.lv](https://80.lv/articles/using-wave-function-collapse-algorithm-for-dioramas)
- WFC se usa para generar niveles en Bad North, Caves of Qud, Townscaper, entre otros. — [mxgmn/WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse)
- El grid de Townscaper se describe como un "wonky quad grid" (rejilla de quads irregular). — [Entrevista a Oskar Stålberg, etao.blog](https://etao.blog/2020/10/13/podcast-94/)

### Inferences
- **Comparativa para terreno destructible + móvil (inferencia del investigador, no extraída de una fuente única):**
  - (a) Surface nets + flat shading: coste de arte casi nulo, edición continua (densidades) o booleana, mallado O(celdas del chunk), una sola pasada; el look "roca facetada" sale gratis con vértices no compartidos o normales por derivadas. Contras: menos control de silueta; la hierba "plana" requiere aplanar/cuantizar vértices por material (como el "cubify" de Roblox).
  - (b) Módulos de marching cubes modelados a mano: máximo control artístico (bordes de acantilado, biseles, piedras modeladas), edición booleana por esquina trivialmente local (cambiar una esquina afecta a 8 celdas). Contras: hasta 256 casos (reducibles por rotación/reflexión; el recuento exacto reducido no se confirmó en la sesión) multiplicados por combinaciones de materiales; más vértices por celda que surface nets; las variantes requieren WFC o selección aleatoria con restricciones de borde.
  - (c) Cubos con jitter/bisel: lo más barato de implementar sobre un mesher cúbico existente, pero no produce rampas ni siluetas inclinadas; el jitter de vértices compartidos debe ser función determinista de la posición de mundo para no abrir grietas entre chunks.
  - (d) Sets de cuñas/rampas: punto medio; es en la práctica un subconjunto pequeño de (b) elegido por reglas de vecindad.
- Un híbrido encaja con el look objetivo (rocas facetadas en rejilla + hierba plana): surface nets binario/por esquina con deformación por material al estilo Roblox ("roca" = jitter pseudoaleatorio; "hierba" = cubificar/cuantizar en Y para tapas planas).
- Los datos de esquina (grid dual) son la representación natural tanto para (a) como para (b), lo que permite empezar por (a) y sustituir más adelante casos concretos por módulos modelados sin cambiar el formato de datos.

### Gaps
- No se pudo leer ningún artículo de Boris the Brave ni la charla de Stålberg directamente (host bloqueado); falta el número real de módulos de Townscaper/Bad North y el recuento de casos de marching cubes tras simetrías (el investigador recuerda la cifra clásica de 15 clases con rotación+reflexión+complemento, y ~50+ si lleno/vacío no son intercambiables, pero NO se verificó en esta sesión).
- No se encontró ningún devlog técnico de Tiny Glade, Voxile, Lay of the Land, Enshrouded, Cloud Gardens, Dinkum, Core Keeper ni del cincelado de Vintage Story; la búsqueda no devolvió fuentes. No se debe afirmar cómo renderizan su terreno a partir de estas notas.
- No se hallaron benchmarks comparativos móviles entre los cuatro enfoques.

## 2. Cómo obtener el look de "roca" facetada de forma procedural

### Takeaway
La receta documentada es: vértice por celda (surface nets) + desplazamiento pseudoaleatorio por material + sombreado plano, ya sea duplicando vértices por triángulo o derivando la normal en el fragment shader con dFdx/dFdy. Roblox usa exactamente la deformación por material en producción.

### Cited Findings
- Roblox aplica deformaciones de vértice por material: desplazamiento pseudoaleatorio y "cubify"; cada material recibe además su propio tratamiento de bordes en el sombreado. — [zeux, SIGGRAPH 2020 (PDF)](https://zeux.io/data/siggraph2020.pdf)
- El sombreado plano requiere las normales reales del triángulo, lo que da aspecto facetado; Catlike Coding cubre dos vías: derivadas en espacio de pantalla y geometry shader. Duplicar vértices aumenta los datos de malla, por lo que conviene seguir compartiendo vértices y derivar la normal. — [Catlike Coding, Flat and Wireframe Shading](https://catlikecoding.com/unity/tutorials/advanced-rendering/flat-and-wireframe-shading/)
- Patrón habitual en GLSL: `normalize(cross(dFdx(pos), dFdy(pos)))`. dFdx/dFdy son aproximaciones calculadas en grupos de 2x2 píxeles. — [Foro Khronos](https://community.khronos.org/t/getting-the-normal-with-dfdx-and-dfdy/70177)
- Alternativa sin derivadas: vértices propios por triángulo (malla no indexada) como en Tuntenfisch/Voxels. — [Tuntenfisch/Voxels](https://github.com/Tuntenfisch/Voxels)
- En los pipelines de pixel art 3D el facetado se combina con materiales toon (bandas de luz cuantizadas); un pipeline Unity 6 URP público agrupa "toon shading, hierba GPU, outline y sharp upscale". — [bababuyyy/unity-isometric-pixel-pipeline](https://github.com/bababuyyy/unity-isometric-pixel-pipeline)

### Inferences
- En WebGL2 las derivadas (`dFdx/dFdy`) están en el núcleo de GLSL ES 3.00, así que la normal plana por derivadas permite mallas indexadas (surface nets comparte ~1 vértice por celda) y reduce memoria/ancho de banda de vértices en móvil. Alternativa también válida en ES 3.00: calificador `flat` en el varying de normal/color con vértice provocador (no verificado en fuentes de la sesión).
- Con render a baja resolución, la normal por derivadas puede mostrar artefactos en bordes de triángulo (los quads 2x2 cruzan aristas); si se ve ruido, usar normal por cara precalculada.
- Variación de color por cara: hash del identificador de triángulo/celda o de la posición de mundo cuantizada, aplicado como desplazamiento de luminosidad antes de cuantizar a paleta; así dos caras coplanares vecinas caen en tonos distintos y se lee la faceta incluso sin outline (inferencia; no se halló una fuente que lo describa).
- El jitter debe ser función pura de la coordenada entera de la celda (hash) y acotado a menos de media celda para evitar triángulos invertidos y garantizar coincidencia entre chunks; al editar, los vértices no tocados no se mueven, evitando "hervido" de la malla.
- Las bandas cel se obtienen con `floor(NdotL * N) / N` o una rampa 1D; con caras planas cada faceta cae entera en una banda, que es precisamente el look de los boulders objetivo.

### Gaps
- No se pudo confirmar en la fuente primaria si Roblox cuantiza posiciones a un grid (resúmenes contradictorios).
- No se encontró ninguna fuente que cuantifique amplitudes de jitter recomendadas ni comparativas visuales surface nets vs. marching cubes para roca estilizada.

## 3. Cómo se renderiza el look "pixel art 3D"

### Takeaway
El pipeline estándar (t3ssel8r, replicado por David Holland en three.js y por kits de Godot/Unity) es: cámara ortográfica, render a un target de baja resolución, detección de bordes con texturas de profundidad y normales (outline oscuro por profundidad, realce claro solo en aristas convexas por normales, kernel de 4 vecinos para 1 px de grosor), snap de la cámara a la rejilla de texels con compensación subpíxel en el upscale, y escalado nearest. La cuantización de paleta y el dither Bayer 4x4 en espacio de pantalla son pases opcionales baratos.

### Cited Findings
- David Holland desarrolló su estilo inspirado en el trabajo de t3ssel8r en Unity; escribió un shader estándar de detección de bordes con las texturas de profundidad y normales de pantalla: la profundidad genera principalmente los contornos de objeto y las normales sirven para realzar aristas. — [David Holland, 3D Pixel Art Rendering](https://www.davidhol.land/articles/3d-pixel-art-rendering/)
- En los vídeos de t3ssel8r (c. 2020) los outlines eran "pixel perfect" y los realces solo aparecían en aristas convexas; Holland aísla las convexas con el producto vectorial de texels vecinos evaluado con varias heurísticas arbitrarias, y usa un kernel de solo arriba/abajo/izquierda/derecha para mantener 1 píxel de grosor. — [David Holland](https://www.davidhol.land/articles/3d-pixel-art-rendering/)
- Problema reportado por Holland: los objetos con outline acabaron en el pase transparente, así que los outlines faltaban en lecturas de la textura de pantalla como la refracción del agua. — [David Holland](https://www.davidhol.land/articles/3d-pixel-art-rendering/)
- Game Dev Atlas atribuye el método a t3ssel8r (descrito por Holland) e indica que un shader de three.js dibuja ambos tipos de arista en una sola pasada, con cámara ajustada a rejilla de texels y baja resolución de render. — [Game Dev Atlas, 3D Pixel Art](https://www.spritefusion.com/game-dev-atlas/pixel-art/3d-pixel-art)
- Implementación de ejemplo: outlines oscurecidos de 1 px en bordes de profundidad (solo en el lado más cercano), realces en aristas convexas, escena renderizada a target de baja resolución y escalada con filtro nearest. — [PR de jonidefjan/legendary-fiesta](https://github.com/jonidefjan/legendary-fiesta/pull/4)
- Snap de cámara: un pipeline Unity 6 URP ajusta la posición de la cámara al punto de rejilla de tamaño-texel más cercano en espacio de vista y compensa el error del snap como offset de UV en el shader de upscale, recuperando movimiento suave con rejilla de píxeles estable; el upscale usa `fwidth` y `smoothstep` para mantener nítidos los bordes de texel. — [bababuyyy/unity-isometric-pixel-pipeline](https://github.com/bababuyyy/unity-isometric-pixel-pipeline)
- Un kit de Godot 4 estilo t3ssel8r combina cámara ortográfica con pixel-snapping y compensación subpíxel, con un upscaler que sincroniza la corrección de deriva de UV con el error subpíxel de la cámara para eliminar el shimmering. — [Godot 3D Pixelart Starter Kit](https://oddpotatodev.itch.io/godot-3d-pixelart-starter-kit)
- Otro proyecto Godot inspirado en t3ssel8r ofrece cámara pixel-perfect con movimiento subpíxel planar. — [Robert-K/godot-3d-pixel-art](https://github.com/Robert-K/godot-3d-pixel-art)
- t3ssel8r tiene un vídeo de progreso titulado "Subpixel Camera for a 3D Pixel Art Game Engine" (contenido no consultado). — [Canal de t3ssel8r](https://www.youtube.com/@t3ssel8r)
- Sin compensación subpíxel, el snap produce píxeles estables pero se nota el salto de cámara como un ligero tartamudeo. — [Otávio Peixoto, 3D Pixel Art](https://otaviopeixoto1.github.io/portfolio/3DPixelArt)
- Con cámara en perspectiva la compensación funciona peor porque el movimiento revela geometría nueva. — [Smooth Pixel Perfect Camera (itch.io)](https://lordkevep.itch.io/smooth-pixel-perfect-camera)
- 2026: el paper "Texel Splatting" (Dylan Ebert, arXiv 2603.14587) propone pixel art estable en perspectiva: la geometría se renderiza a un cubemap desde un origen de sonda fijo (posición de cámara redondeada al vértice de rejilla más cercano), se sombrea por texel de cubemap y se "salpica" a pantalla como quads en espacio de mundo; los outlines salen de discontinuidades de ID de objeto (siluetas) y de normales (pliegues), aplicados como cambios de luminosidad en OKLab. Cita el vídeo de Unity de t3ssel8r. — [arXiv 2603.14587](https://arxiv.org/abs/2603.14587)
- En three.js basta con fijar el tamaño del renderer a la baja resolución, escalar el canvas con CSS y poner `image-rendering: pixelated`; cada píxel se restringe a los colores de una paleta activa pasada al shader como array de `THREE.Color`. — [Artículo de nas.sr (copia en gwern.net)](https://gwern.net/doc/www/nas.sr/39c627cec4c823933507b5fa60945609da685375.html)
- Cuantización perceptual: un crate de Bevy hace búsqueda del color más cercano en espacio CIELAB. — [bevy_pixel_art_shader](https://docs.rs/crate/bevy_pixel_art_shader/latest)
- Dither ordenado Bayer 4x4 alineado a píxeles de pantalla como pase de posprocesado en three.js; al estar fijo a los píxeles de pantalla no "nada" sobre las superficies. — [niccolofanton/dithering-shader](https://github.com/niccolofanton/dithering-shader); [three-pixelate-showcase](https://awesome.ecosyste.ms/projects/github.com%2Fwoodneck%2Fthree-pixelate-showcase)
- Shader de dither para Godot con paletas y patrones de dither configurables. — [samuelbigos/godot_dither_shader](https://github.com/samuelbigos/godot_dither_shader)
- Alternativa sin shader de bordes: render a un cuarto de resolución, materiales toon y outlines de 1 px con `EdgesGeometry` (sin realce convexo por profundidad/normales). — [paprika3d, Make a 3D game look pixelated](https://paprika3d.com/docs/guides/make-a-3d-game-look-pixelated)
- Trampa en three.js: si solo los objetos con outline entran en los buffers de profundidad/normales, los outlines se ven a través de objetos que están delante. — [three.js forum](https://discourse.threejs.org/t/how-to-render-full-outlines-as-a-post-process-tutorial/22674)
- Para objetos móviles, redondear su posición al múltiplo más cercano del tamaño de píxel evita aliasing/shimmering. — [TheCodecOfficial, blog Pixel Art](https://thecodecofficial.github.io/Blog/PixelArt/)

### Inferences
- El render a baja resolución es además la mayor optimización para móvil WebGL2: el coste de fragment (bordes, toon, agua) se paga sobre p. ej. 1/9 a 1/16 de los píxeles; esto libera presupuesto para sombras suaves y pases de profundidad/normales.
- En WebGL2 el pase de normales puede obtenerse con MRT (`drawBuffers`) en el mismo pase de color, y la profundidad con textura `DEPTH_COMPONENT24`; ambos están en el núcleo de WebGL2 (conocimiento del investigador, no verificado en la sesión).
- Para un terreno en rejilla, la rejilla de mundo sutil se dibuja mejor en el shader del terreno (`fract(worldPos.xz)` con umbral de 1 texel) que con geometría; al ir alineada con el mundo se beneficia del mismo snap de cámara.
- El dither Bayer debe aplicarse en coordenadas de píxel del target de baja resolución, y desplazarse con el mismo offset entero del snap de cámara si se quiere que el patrón quede anclado al mundo durante el scroll.
- Texel splatting (2026) resuelve la perspectiva pero exige cubemap + splats; para un objetivo móvil con cámara ortográfica/isométrica el snap clásico de t3ssel8r es suficiente y más barato.

### Gaps
- No se accedió a ningún vídeo/escrito propio de t3ssel8r; todo lo atribuido a él viene de terceros (Holland, Game Dev Atlas, kits de la comunidad).
- No se pudieron extraer del artículo de Holland resoluciones concretas, umbrales de borde ni el código; el host estaba bloqueado.
- No se encontraron datos sobre el render de baja resolución de "A Short Hike" ni mediciones de rendimiento móvil de estos pipelines.

## 4. Asignación de materiales sobre vóxeles suaves

### Takeaway
Como las superficies suaves no admiten UV clásico, lo estándar es proyección triplanar con mezcla por normal (hierba donde la normal mira hacia arriba, roca en laterales) y/o un material dominante por vértice almacenado en el grid; el umbral de pendiente se ajusta con smoothstep o corte duro.

### Cited Findings
- La documentación de Godot Voxel Tools indica que no se puede usar UV clásico en superficies de vóxel suaves; propone un shader triplanar y comprobar la normal de la superficie para mezclar hierba y roca, y nieve por encima de cierta altura. — [Voxel Tools, Smooth terrains](https://voxel-tools.readthedocs.io/en/latest/smooth_terrain/)
- El triplanar texturiza la geometría tres veces, una por eje, y mezcla el resultado; la elevación o la pendiente pueden decidir qué textura usar. — [Tuts+, Use Tri-Planar Texture Mapping for Better Terrain](https://code.tutsplus.com/use-tri-planar-texture-mapping-for-better-terrain--gamedev-13821a)
- Un shader triplanar de Godot sugiere extenderlo para sombrear distinto los planos positivo y negativo, p. ej. solo la cara superior como hierba. — [Godot Shaders, Triplanar Mapping](https://godotshaders.com/shader/triplanar-mapping/)
- Jason Booth advierte de que las normales de terreno suelen ser suaves, lo que complica usar la normal de malla para la mezcla por pendiente. — [Jason Booth, Improved Triplanar projections](https://medium.com/@jasonbooth_86226/improved-triplanar-projections-b990a49637f9)
- Un material comercial de Unreal para terreno de vóxeles usa dos reglas de pendiente independientes (tierra en pendientes moderadas, roca en caras empinadas), cada una con ángulo de inicio, rango de caída e intensidad, y una vista de depuración de pendiente tipo mapa de calor. — [Terraforge Material Builder (foro Unreal)](https://forums.unrealengine.com/t/brahoule-studio-terraforge-material-builder-for-voxel-landscape/2746543)
- Roblox asigna a cada vértice un único material dominante desde la ocupación del grid; Tuntenfisch/Voxels usa un índice de material por vértice para elegir texturas. — [zeux, SIGGRAPH 2020 (PDF)](https://zeux.io/data/siggraph2020.pdf); [Tuntenfisch/Voxels](https://github.com/Tuntenfisch/Voxels)

### Inferences
- Con sombreado plano, la normal de cara es constante por triángulo, así que la regla "hierba si normal.y > umbral" produce cortes duros por faceta: exactamente el look objetivo (tapas verdes planas, laterales de roca gris) sin mezcla difusa. Conviene combinarla con el material almacenado en el vóxel: el vóxel dice "tierra con hierba" y la pendiente decide tapa/lateral.
- Para evitar el coste triplanar (3 muestras) en móvil: con texturas de pixel art y caras planas se puede elegir UN solo eje dominante por fragmento (`argmax(abs(normal))`) y muestrear una vez con filtro nearest; no hay mezcla que esconder porque los cortes duros son deseables.
- Patrones de texel procedurales sin textura: cuantizar la posición de mundo a una rejilla de texels (`floor(worldPos * texelsPorUnidad)`), aplicar un hash y usarlo para elegir entre 2-4 tonos de la paleta; da "ruido de píxeles" estable anclado al mundo, sin memoria de textura ni problemas de costuras entre chunks (inferencia del investigador; no se halló una fuente que lo documente).
- La franja de hierba que "cuelga" sobre el borde de roca puede hacerse en shader con la altura relativa al borde superior (dato por vértice) en lugar de geometría extra.

### Gaps
- No se encontraron fuentes sobre triplanar específicamente con texturas pixel-art (densidad de texel constante, nearest) ni sobre patrones de texel procedurales en shader para este estilo.
- No se verificó cómo asignan materiales Enshrouded, Lay of the Land o Voxile.

## 5. Agua estilizada

### Takeaway
La técnica base documentada es un plano con color en función de la diferencia entre la profundidad de escena y la del agua, y espuma en la orilla modulando el umbral de corte de un ruido con esa misma diferencia; funciona en WebGL (tutorial de PlayCanvas, ports a Babylon/three.js). Para el estilo pixel art no se hallaron fuentes específicas: el pixelado lo aporta el render a baja resolución.

### Cited Findings
- La serie "Creating Toon Water for the Web" (PlayCanvas) cubre vertex shaders y buffer de profundidad para agua estilizada con líneas de espuma y refracción, aplicable a cualquier entorno WebGL; la textura de profundidad es una imagen de pantalla completa con las mismas dimensiones que el target. — [Tuts+, Toon Water for the Web Part 2](https://code.tutsplus.com/creating-toon-water-for-the-web-part-2--cms-30485t)
- Para la espuma de orilla se modula el umbral de corte del ruido según la profundidad del agua; la profundidad puede dirigir a la vez color, opacidad, refracción y espuma, pero el valor obtenido no es la profundidad vertical del agua (es a lo largo del rayo de vista). — [Alexander Ameye, Stylized Water Shader](https://alexanderameye.github.io/notes/stylized-water-shader)
- Fallo conocido: la espuma de borde se dibuja aunque la malla o parte de ella esté por encima del agua. — [three.js forum, Unlit water shader with foam](https://discourse.threejs.org/t/unlit-water-shader-with-foam/11641/2)
- En un port a Babylon.js hay que incluir explícitamente los objetos (p. ej. el barco) en el mapa de profundidad para que aparezca la espuma a su alrededor. — [Babylon.js forum](https://forum.babylonjs.com/t/simple-stylized-water-shader/17672)
- Recomendación de usar una máscara de orilla derivada de la profundidad para que la espuma sepa dónde está la playa. — [GameDev.net Shader Lab, Stylized Water Surface](https://gamedev.net/shaderlab/37-stylized-water-surface/)
- Holland reporta interacción problemática entre outlines y refracción del agua (objetos con outline ausentes en la textura de pantalla). — [David Holland](https://www.davidhol.land/articles/3d-pixel-art-rendering/)

### Inferences
- Alternativa más barata y robusta para terreno de vóxeles (inferencia del investigador): como el terreno ES un grid, se puede calcular en CPU una textura pequeña de "distancia a tierra" (SDF 2D en el plano del agua, 1 texel por celda o por media celda) y actualizarla solo en las celdas editadas. La espuma sale de `distancia < umbral + ruido`, sin pase de profundidad, sin el error de ángulo de vista y sin el fallo de espuma en objetos por encima del agua. Con cámara ortográfica fija ambos métodos son estables, pero el SDF evita depender de `DEPTH_TEXTURE` y de la precisión de profundidad en móviles.
- Destellos ("sparkles") pixelados: hash sobre la posición de mundo cuantizada a texels más un término temporal por pasos (`floor(time * fps)`), con umbral alto; al estar cuantizado a la rejilla de texels del mundo, cada destello ocupa 1-2 píxeles del target de baja resolución y no parpadea al mover la cámara si esta está ajustada a la rejilla.
- Color por bandas: cuantizar la profundidad (o la distancia SDF) en 2-3 escalones produce los anillos azul oscuro / azul medio del look objetivo; la animación de espuma debe ir a framerate bajo y por pasos para leer como pixel art animado a mano.
- Plano único sin desplazamiento de vértices ni refracción es lo adecuado para móvil; la refracción exige copiar el color de escena (pase extra) y Holland documenta que complica los outlines.

### Gaps
- No se encontró ninguna fuente sobre agua específicamente en estilo pixel art 3D (snap a rejilla, paleta limitada, sparkles) ni sobre espuma basada en SDF para terreno de vóxeles; el buscador lo señaló explícitamente como ausente.
- Sin datos de coste del pase de profundidad ni de precisión de texturas de profundidad en GPUs móviles.

## 6. Matas de hierba y decoración

### Takeaway
La referencia documentada (Holland, replicando a t3ssel8r) usa hierba como quads instanciados; un pipeline Unity público la hace en GPU. No se halló documentación de matas dibujadas por shader; los billboards son baratos pero se ven planos desde ángulos altos.

### Cited Findings
- El artículo de Holland cubre hierba renderizada como quads instanciados dentro de su estilo pixel art 3D inspirado en t3ssel8r. — [David Holland, 3D Pixel Art Rendering](https://www.davidhol.land/articles/3d-pixel-art-rendering/)
- Un pipeline isométrico pixel art para Unity 6 URP incluye "GPU grass" junto a toon shading, outline y sharp upscale. — [bababuyyy/unity-isometric-pixel-pipeline](https://github.com/bababuyyy/unity-isometric-pixel-pipeline)
- Los billboards son muy eficientes en GPU pero se ven planos desde ángulos elevados. — [hexaquo, Grass Rendering Series Part 1: Theory](https://hexaquo.at/pages/grass-rendering-series-part-1-theory/)
- Una técnica de otro autor mezcla el color del plano del suelo con la textura de hierba según la distancia a cámara (cercano a "muestrear el color del terreno"); no es la implementación de t3ssel8r. — [DKNazar, fine grass](https://dknazar.github.io/fine-grass)

### Inferences
- Con cámara ortográfica de ángulo fijo (isométrica), el defecto de "billboard plano desde arriba" no aplica igual: el quad siempre se ve con el mismo ángulo, así que un único quad orientado a cámara por mata con un sprite pixel-art (alpha test, sin blending) es suficiente y más barato que cruces de dos quads.
- Para integrarse con el suelo, las matas deben usar el mismo color/banda de luz que la hierba bajo ellas (muestrear color/sombra del terreno en la base de la mata en vez de iluminar el quad con su propia normal); así se leen como textura del suelo y no como objetos pegados. Se suele atribuir esta idea a t3ssel8r, pero NO se pudo verificar en la sesión.
- Destructibilidad: generar las instancias por chunk durante el re-mallado (para cada cara superior de hierba, posición determinista por hash de celda; densidad mayor en celdas cuyo vecino lateral es aire para concentrar matas "cerca de los bordes" como en el look objetivo). Al editar un chunk se regenera su buffer de instancias; coste despreciable frente al mallado.
- Alternativa por shader: dibujar las matas dentro del fragment shader de la cara superior (patrón de texels por hash en celdas cercanas al borde, usando un atributo "distancia al borde"). Cero geometría extra y cero draw calls, pero las matas no sobresalen de la silueta; válido como LOD lejano o para móviles de gama baja.
- En WebGL2 el instanciado (`drawArraysInstanced`, `vertexAttribDivisor`) es núcleo, de modo que miles de quads en 1 draw call por chunk (o un único buffer global) caben en presupuesto móvil, sobre todo renderizando a baja resolución con alpha test.

### Gaps
- No se pudo verificar la técnica exacta de hierba de t3ssel8r (muestreo de color de terreno, viento, sombreado) por falta de acceso a fuentes primarias.
- No se encontraron fuentes sobre matas pixel-art dibujadas por shader ni comparativas de rendimiento instancias vs. shader en móvil.
