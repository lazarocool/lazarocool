# Algoritmos de extracción de isosuperficie para terreno de vóxeles NO cúbico (suave / low-poly facetado) y destruible — estado a 2026

> Nota de método (leer antes de usar estas notas). El entorno de investigación bloqueó por red varias fuentes primarias pedidas: `0fps.net`, `transvoxel.org`, `ngildea.blogspot.com`, `voxel-tools.readthedocs.io`, `gamedev.net`, `en.wikipedia.org` y `web.archive.org`. Lo que sí se pudo leer completo: los repos de GitHub (fast-surface-nets-rs incl. `lib.rs`, building-blocks y sus release notes, godot_voxel `doc/source/smooth_terrain.md` e issue #24, fast_dual_contouring, EricLengyel/Transvoxel). El resto se conoce solo por fragmentos de buscador y está marcado como **(solo fragmento)**. Todo lo que procede de conocimiento general no verificado en esta sesión está en "Inferencias" o "Lagunas", nunca en "Hallazgos citados".

## 1. Comparativa de algoritmos: cómo funciona cada uno, conteo de vértices/triángulos, velocidad, aristas vivas, calidad de malla, complejidad, aptitud low-poly y edición en tiempo real

### Takeaway
Hay dos familias: **primales** (Marching Cubes y derivados: vértices sobre las aristas de la rejilla, triángulos por tabla de casos) y **duales** (Surface Nets, Dual Contouring, DMC: un vértice por celda, un quad por arista con cambio de signo). Las duales dan menos geometría y más regular; solo las que usan datos Hermite (DC, CMS, DMC de Schaefer) conservan aristas vivas, a cambio de mucha más complejidad y memoria.

### Cited Findings

**Marching Cubes (MC) y variantes**
- MC es "simple de implementar", pero tiene casos ambiguos y "no puede reproducir aristas vivas"; las versiones ingenuas suelen omitir el compartido de vértices, lo que da normales planas o lentitud frente a Transvoxel. — [Zylann/godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- MC tiende a sobre-suavizar las aristas vivas salvo con una rejilla muy fina (coste en memoria). — [Patente USPTO "Volumetric sculpting using dual contouring" (solo fragmento)](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12626474)
- "Marching cubes produce triángulos feos, es bien sabido, pero estas degeneraciones se arreglan fácilmente con colapsos de arista". — [DTU, Isosurface Polygonization (J. A. Bærentzen) (solo fragmento)](https://people.compute.dtu.dk/janba/gallery/polygonization.html)
- Lorensen y Cline publicaron MC en SIGGRAPH 1987; incluso con las mejoras a la tabla de triangulación, las mallas seguían teniendo incoherencias topológicas. — [Wikipedia, Marching cubes (solo fragmento)](https://en.wikipedia.com/wiki/Marching_cubes)
- MC por sí solo no especifica cómo tratar LOD entre regiones de distinta resolución. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)

**Transvoxel (Lengyel)**
- "Transvoxel es una extensión de Marching Cubes que puede usarse para crear mallas suaves a partir de datos de vóxeles"; añade mallas de transición que cosen bloques de distinto LOD sin grietas. — [godot_voxel, smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- Zylann lo describe como "un buen candidato de nivel de entrada para terreno de vóxeles grande en un juego" y "muy rápido" porque no necesita octrees ni hashmaps y el compartido de vértices está incorporado; contras: no maneja aristas vivas. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- Restricción: dos bloques adyacentes solo pueden tener la misma resolución o una el doble de la otra. — [crate `transvoxel` (Rust), docs.rs (solo fragmento)](https://docs.rs/transvoxel)
- Las tablas de datos de Transvoxel están publicadas en GitHub bajo licencia MIT. — [EricLengyel/Transvoxel](https://github.com/EricLengyel/Transvoxel)
- Existe una implementación Rust mantenida: crate `transvoxel` 2.0.0, fechada 11-nov-2025. — [docs.rs transvoxel 2.0.0 (solo fragmento)](https://docs.rs/crate/transvoxel/2.0.0/source/README.md)

**Naive Surface Nets (SN)**
- Funcionamiento (implementación de referencia): cada cubo con cambio de signo recibe **un** vértice colocado en el promedio (centroide) de los cruces de sus aristas, calculados por interpolación lineal `v1/(v1-v2)`; por cada arista paralela a X/Y/Z que cruza la superficie se emite un quad que conecta los vértices de los 4 cubos vecinos; el quad se parte por la **diagonal más corta**. — [fast-surface-nets-rs, `src/lib.rs`](https://github.com/bonsairobo/fast-surface-nets-rs/blob/main/src/lib.rs)
- SN y DC son "casi lo mismo": DC usa datos Hermite (derivadas) para estimar el punto de superficie, SN usa una interpolación/promedio más simple. — [fast-surface-nets-rs README](https://github.com/bonsairobo/fast-surface-nets-rs)
- Según el artículo de 0fps (Mikola Lysenko), para geometrías pequeñas MC y SN rinden de forma comparable, y SN produce "algo menos de la mitad" de facetas que MC — con la salvedad de que se comparan triángulos de MC con quads de SN. — [0fps, Smooth Voxel Terrain Part 2 (solo fragmento)](https://0fps.net/2012/07/12/smooth-voxel-terrain-part-2/)
- Resumen de Zylann del mismo artículo: SN produce muchas menos caras que MC y corre aproximadamente el doble de rápido a alta complejidad. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- La triangulación ingenua de los quads de SN da malos resultados; se recomienda partir por la diagonal más corta. — [DTU, Isosurface Polygonization (solo fragmento)](https://people.compute.dtu.dk/janba/gallery/polygonization.html)
- En VTK, Kitware reporta que SurfaceNets es mucho más rápido que Discrete Marching Cubes incluso en secuencial; lo atribuye a que MC requiere asignación de memoria incremental. (Contexto: datos médicos/segmentación, no juegos.) — [Kitware, Really Fast Isocontouring (solo fragmento)](https://www.kitware.com/really-fast-isocontouring/)
- En un hilo de GameDev.net se afirma que varios autores de plugins de vóxeles se pasaron a surface nets (sin dar razón de rendimiento) y que "Surface Nets no es una solución de LOD, solo un método para extraer la isosuperficie". — [GameDev.net, surface nets LOD chunk structure (solo fragmento)](https://gamedev.net/forums/topic/719387-surface-nets-lod-chunk-structure/?page=1)

**Dual Contouring (DC), QEF y Manifold DC**
- DC (Ju, Losasso, Schaefer, Warren, 2002) contornea una rejilla con signos cuyas aristas llevan datos Hermite (puntos exactos de intersección + normales); con esas normales define una función de error cuadrática (QEF) por hoja del octree. — [Ju et al. 2002, "Dual Contouring of Hermite Data"](https://www.cs.wustl.edu/~taoju/research/dualContour.pdf)
- Schaefer y Warren (seguimiento): el paper original introdujo un solver QEF basado en QR numéricamente estable; fusionar con QR cuesta ~150 operaciones frente a ~10 con ecuaciones normales; su método del "mass point" mejora la colocación del vértice en el caso de rango deficiente. — [Schaefer & Warren, "Dual Contouring: The Secret Sauce" (solo fragmento)](https://people.eecs.berkeley.edu/%7ejrs/meshpapers/SchaeferWarren2.pdf)
- Contras prácticos según Zylann: DC requiere normales/gradiente (Hermite), costosos de generar y que consumen mucha memoria en regiones editadas; las celdas no pueden evaluarse de forma independiente y los casos límite son complejos; el cosido de LOD seguía sin resolverse en su evaluación. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- DC crea un único vértice por celda y lo conecta con celdas adyacentes que comparten una arista con cambio de signo, "resultando en geometría non-manifold siempre que aparece una configuración de signos ambigua". — [Manson & Schaefer, Isosurfaces over simplicial partitions (solo fragmento)](https://people.engr.tamu.edu/schaefer/research/iso_simplicial.pdf)
- Manifold Dual Contouring (Schaefer, Ju, Warren) añade un test recursivo de seguridad topológica durante el clustering de vértices para garantizar geometría manifold; el clustering de vértices por sí solo no basta. — [Schaefer et al., Manifold DC (TVCG) (solo fragmento)](https://people.engr.tamu.edu/schaefer/research/dualsimp_tvcg.pdf); [diapositivas](https://people.engr.tamu.edu/schaefer/research/slides/manifoldDC.pdf)
- Un comentarista en godot_voxel considera Manifold DC la mejor variante de DC a implementar y afirma que es "considerablemente más rápida y precisa" que DC estándar. (Opinión de comentarista, no medición.) — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- La versión "rápida" de Nick Gildea es una DC simplificada: **no construye octree**, contornea una rejilla regular (como la rejilla de hojas del DC original), luego reduce la malla con un simplificador aparte; usa un solver QEF SIMD (`qef_simd.h`) tanto para colocar vértices como en la simplificación. El README no da cifras de rendimiento. — [nickgildea/fast_dual_contouring](https://github.com/nickgildea/fast_dual_contouring)
- En el sample de DC de Gildea, el código de octree sigue el de referencia de Tao Ju y la implementación del QEF es de un tercero (/u/unzret). — [nickgildea/DualContouringSample (solo fragmento)](https://www.github.com/nickgildea/DualContouringSample)
- La calidad de malla de DC depende de la colocación del vértice; DC conserva aristas vivas mejor que SN a costa de más cómputo y topología más compleja. — [arXiv 2509.13306, Temporally Smooth Mesh Extraction for Procedural Scenes (solo fragmento)](https://arxiv.org/html/2509.13306v1)

**Dual Marching Cubes (DMC)**
- Hay dos algoritmos distintos con ese nombre. (a) Nielson: extiende la idea de Surface Nets con un vértice **por componente de contorno** en vez de uno por celda; produce mallas manifold salvo aristas non-manifold cuando la superficie forma un túnel entre dos celdas (resoluble con post-proceso). — [Zint et al., Springer 2021 (solo fragmento)](https://link.springer.com/article/10.1007/s00371-021-02139-w)
- (b) Schaefer & Warren: coloca vértices en los rasgos del campo de distancia y ejecuta MC sobre la rejilla dual; "los rasgos finos pueden reproducirse sin subdivisión excesiva", pero puede crear superficies auto-intersecantes cuando las celdas duales no son convexas. — [Schaefer & Warren, Dual Marching Cubes](https://people.engr.tamu.edu/schaefer/research/dmc.pdf)
- Experiencia de Zylann con su `VoxelMesherDMC`: adaptativo y con soporte nominal de aristas vivas (su versión se salta el QEF por velocidad), pero la parte adaptativa "no funcionó bien", sobre todo por el campo de distancias de 8 bits; nunca se implementó texturizado y el desarrollo se paró cuando Transvoxel tomó el relevo. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- Un comentario de 2024 en ese issue reporta que No Man's Sky pasó de Dual Contouring a Dual Marching Cubes para reducir conteo de vértices y memoria. (Afirmación de terceros, no verificada con fuente de Hello Games.) — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)

**Cubical Marching Squares (CMS)**
- Ho et al., Eurographics 2005 (CGF 24(3), pp. 537–545): convierte MC 3D en marching squares 2D sobre las caras del cubo; ataca a la vez inconsistencia topológica, grietas con resolución adaptativa, mala conservación de aristas vivas y dependencia entre celdas; usa datos Hermite para resolver la ambigüedad. Los autores lo califican de "relativamente simple y fácil de implementar". — [Ho et al. 2005, CMS](https://www.csie.ntu.edu.tw/~cyy/publications/papers/Ho2005CMS.pdf)
- Valoración contraria de un practicante: Zylann lo considera "más complejo"; su ventaja es eliminar la dependencia entre celdas, lo que facilita la paralelización. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24) (contradice la autovaloración de [Ho et al.](https://www.csie.ntu.edu.tw/~cyy/publications/papers/Ho2005CMS.pdf))

**Malla "blocky" + suavizado / aspecto de bloques desde un mesher suave**
- Con Transvoxel se obtiene un aspecto de bloques saturando el SDF a −1/1 en el generador (p. ej. multiplicando por un número grande antes de `set_voxel_f`, que hace clamp), y ayuda un sombreado de arista dura en el shader. — [godot_voxel, smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- Un SDF binario 0/1 "no puede representar curvas"; el SDF con gradiente es lo que permite a Transvoxel interpolar polígonos suaves. — [godot_voxel, smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- building-blocks ofrece greedy meshing "estilo Minecraft" además de Surface Nets y height maps; el greedy meshing es ~3× más rápido que Surface Nets por chunk en sus benchmarks (ver sección 3). — [bonsairobo/building-blocks](https://github.com/bonsairobo/building-blocks); [release notes](https://github.com/bonsairobo/building-blocks/releases)

**Sombreado plano (low-poly)**
- Las mallas suaves comparten vértices por defecto (menos memoria). Para sombreado plano se calcula la normal en el fragment shader con el producto vectorial de `dFdx`/`dFdy` de la posición (el orden difiere entre Vulkan y OpenGL). — [godot_voxel, smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)

### Inferences
Tabla-resumen (síntesis del investigador; las celdas sin cita arriba son conocimiento general del dominio, **no verificado en esta sesión**):

| Algoritmo | Vértices / triángulos | Velocidad CPU | Aristas vivas | Calidad de malla | Complejidad de implementación | Look low-poly flat | Edición en tiempo real |
|---|---|---|---|---|---|---|---|
| Marching Cubes | Alto: hasta 5 tri/celda; ~2× las facetas de SN | Buena, tabla 256 casos; lenta si no se comparten vértices | No | Slivers frecuentes; grietas/agujeros si no se resuelve ambigüedad | Baja (tablas) | Regular: los slivers y triángulos diminutos se notan mucho con flat shading | Buena: cada celda es independiente |
| Marching Tetrahedra | Aún más triángulos que MC | Peor que MC | No | Sin ambigüedad, pero triangulación anisótropa | Muy baja | Mala (ruido de facetas) | Buena |
| MC33 / asymptotic decider | ≈ MC | Algo más lenta | No | Topológicamente correcta | Media-alta (tablas grandes) | ≈ MC | Buena |
| Transvoxel | ≈ MC + celdas de transición | Muy buena (según Zylann) | No | ≈ MC, sin grietas entre LOD | Media-alta (tablas de transición, shader de posición secundaria) | ≈ MC | Buena en LOD0; solo LOD0 editable en godot_voxel |
| Naive Surface Nets | Bajo: 1 vértice/celda de superficie, 2 tri por arista cruzada | Muy buena (~20 M tri/s un núcleo) | No (redondea) | Quads regulares; vértices non-manifold posibles; adelgaza rasgos finos | Muy baja (~cientos de líneas) | **Muy buena**: facetas grandes y regulares | Muy buena: remesh por chunk barato |
| Dual Contouring (QEF) | ≈ SN (misma conectividad) | Peor: QEF/SVD por celda + datos Hermite | **Sí** | Buena si el QEF está bien condicionado; puede auto-intersecar; non-manifold | Alta | Excelente para aristas duras "talladas", pero cara | Regular: hay que almacenar/recalcular normales por arista tras editar |
| Manifold DC | ≥ SN (varios vértices por celda) | Peor que DC | Sí | Manifold garantizado | Muy alta (octree + clustering) | Como DC | Regular |
| DMC (Nielson) | Ligeramente > SN | ≈ SN + tabla | No | Casi manifold | Media | Buena | Buena |
| DMC (Schaefer-Warren) | Adaptativo | Peor (octree + dual grid) | Sí | Posible auto-intersección | Alta | — | Mala/regular |
| Cubical Marching Squares | ≈ MC | Peor | Sí | Consistente, sin grietas adaptativas | Alta (pese a lo que dicen los autores) | — | Buena en teoría (celdas independientes) |
| Blocky + bevel/suavizado | Bajo con greedy meshing | La más rápida | Sí (todo son aristas) | Perfecta/axis-aligned | Baja | Da look "bloque biselado", no terreno orgánico | Excelente |

- Para flat shading, DC y SN comparten conectividad; la diferencia visual es que SN siempre redondea las esquinas, lo cual en low-poly suele leerse como "roca facetada suave" y es aceptable; DC solo compensa si el diseño exige aristas rectas nítidas (edificios, cortes limpios).
- Con sombreado plano, las normales por vértice dejan de ser necesarias, lo que elimina una parte del coste de SN/MC (no hay que muestrear el gradiente) y hace irrelevante la ventaja de "normales de alta calidad".
- Flat shading por derivadas en el fragment shader (`dFdx/dFdy`) permite mantener vértices compartidos e índices (malla más pequeña) en vez de duplicar vértices por triángulo; relevante para memoria en móvil. Requiere derivadas en el shader (estándar en GLES3/WebGL2).

### Gaps
- No se pudo leer el texto completo de 0fps (host bloqueado): la descripción exacta de Lysenko de MC/MT/SN y su conclusión textual no están verificadas más allá de los fragmentos.
- Cifras de MC33 (33 casos), los 15 casos únicos de MC, el asymptotic decider, la historia de la patente de MC y el conteo de clases de equivalencia de Transvoxel (de memoria: 512 configuraciones de celda de transición reducidas a 73 clases; MC modificado con 18 clases) **no se pudieron verificar** (Wikipedia y transvoxel.org bloqueados). Tratar como no confirmadas.
- Detalle del QEF en Ju et al. (SVD truncada con sesgo al mass point, clamp del vértice a la celda): conocido de memoria, no verificado en esta sesión.
- No se encontró ninguna comparación cuantitativa de slivers/calidad de triángulo MC vs SN vs DC en contexto de juegos.
- Blog de Nick Gildea (seams, LOD, problemas de QEF) inaccesible; solo se obtuvo el fragmento: "usar chunks permite procesar rápido las modificaciones del terreno… hay que rellenar todas las grietas entre chunks, creando un seam" — [ngildea.blogspot.com (solo fragmento)](https://ngildea.blogspot.com/2014/09/dual-contouring-chunked-terrain.html).

## 2. ¿Qué algoritmo da la mejor relación calidad/rendimiento para terreno low-poly destruible en hardware móvil, y qué recomiendan los practicantes?

### Takeaway
La evidencia disponible apunta a **Naive Surface Nets sobre chunks pequeños con padding de 1 vóxel** como mejor compromiso para low-poly destruible en móvil/web: menos de la mitad de facetas que MC, implementación trivial, remesh por chunk del orden de 0,1–1 ms en escritorio, y conectividad regular que queda bien con flat shading. Transvoxel es la alternativa preferida cuando el requisito dominante es LOD sin costuras a gran escala; DC/Manifold DC solo se justifican si hacen falta aristas vivas.

### Cited Findings
- **Lysenko (0fps)**: SN produce algo menos de la mitad de facetas que MC en su benchmark y rinde de forma comparable en geometrías pequeñas. — [0fps (solo fragmento)](https://0fps.net/2012/07/12/smooth-voxel-terrain-part-2/); resumen de Zylann: ~2× más rápido a alta complejidad — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- **bonsairobo**: su stack (building-blocks → feldspar) usa Surface Nets para terreno suave y greedy meshing para cúbico; no implementa MC ni DC. building-blocks está archivado (solo lectura desde 13-nov-2023) y sus piezas útiles se extrajeron a crates pequeños con API `[T]` (p. ej. `fast-surface-nets`). — [bonsairobo/building-blocks](https://github.com/bonsairobo/building-blocks)
- **feldspar (bonsairobo)**: LOD por downsampling de chunks, mapeo de textura biplanar y mezcla de materiales. — [awesome.ecosyste.ms, ficha de feldspar (solo fragmento)](https://awesome.ecosyste.ms/projects/github.com%2Fbonsairobo%2Ffeldspar)
- **Zylann (godot_voxel)**: el único mesher suave documentado en la página de terreno suave es `VoxelMesherTransvoxel`; su razonamiento: rápido, sin octrees ni hashmaps, vértices compartidos, LOD resuelto; DMC quedó estancado. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md); [issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- **Voxel Plugin (Unreal, versión legacy UE 4.23–4.25)**: "2 modos: smooth (marching cubes con transvoxel para LODs) o cubic (con LODs también)". — [Foro Unreal, hilo Voxel Plugin (solo fragmento)](https://forums.unrealengine.com/t/voxel-plugin/98080)
- **Voxel Plugin 2**: anunciado con Nanite/Lumen en runtime, teselación, splines, materiales ilimitados, esculpido y PCG; el artículo no menciona el algoritmo de mallado. — [80.lv (solo fragmento)](https://80.lv/articles/voxel-plugin-2-for-unreal-engine-5-announced/)
- **Joris AR (planetas de vóxeles destruibles)**: eligió surface nets "porque se adapta mejor a mallar entre chunks de distintos niveles de detalle". — [jorisar.github.io, Large-Scale Smooth Voxel Terrain (solo fragmento)](https://jorisar.github.io/portfolio/posts/smoothvoxelterrain)
- **Opinión contraria sobre LOD**: un desarrollador en GameDev.net sostiene que MC + Transvoxel es el único enfoque de LOD totalmente sin costuras que ha encontrado; DC puede casar entre fronteras de LOD en teoría pero le resultó difícil. — [GameDev.net, Isosurface Extraction method (solo fragmento)](https://gamedev.net/forums/topic/705048-isosurface-extraction-method/5420693/) — en tensión con [Joris AR](https://jorisar.github.io/portfolio/posts/smoothvoxelterrain)
- **Móvil**: en ese mismo hilo, para un objetivo móvil/Switch se dijo que las técnicas de render directo (raymarching) difícilmente funcionan en móvil, así que la extracción de polígonos es la vía práctica. — [GameDev.net (solo fragmento)](https://gamedev.net/forums/topic/705048-isosurface-extraction-method/5420693/)
- **Gildea**: incluso el autor de referencia de DC para juegos publicó una versión simplificada sin octree sobre rejilla regular, es decir, estructuralmente un Surface Nets con colocación QEF. — [nickgildea/fast_dual_contouring](https://github.com/nickgildea/fast_dual_contouring)

### Inferences
- Recomendación sintetizada para "low-poly destruible en móvil": **Surface Nets en rejilla regular, chunks 16³ (o 32³) con padding, flat shading por derivadas en el fragment shader, sin normales por vértice, materiales por id de vóxel**. Razones: (1) mínima geometría → menos vértices que subir a la GPU en cada edición, que en móvil/WebGL suele ser el cuello de botella; (2) sin tablas de 256 casos ni datos Hermite → menos memoria y código; (3) un vértice por celda da facetas de tamaño ≈ vóxel, que es exactamente la estética low-poly; (4) el remesh es local: una edición solo ensucia el chunk tocado y los vecinos cuyo padding cambia.
- Un truco barato para low-poly "más anguloso" sin DC: sesgar la posición del vértice de SN (p. ej. interpolar entre centro de celda y centroide, o cuantizarla) para controlar cuánto se redondea; con factor 0 se obtiene una malla tipo bloque. (Inferencia; no localizada fuente que lo mida.)
- Si el mundo es pequeño/medio (típico en móvil), el LOD puede evitarse por completo y con ello desaparece la principal ventaja de Transvoxel.
- DC completa es mala apuesta en móvil: almacenar Hermite (posición + normal por arista) multiplica la memoria por vóxel, y en regiones editadas las normales deben persistirse (lo confirma la queja de Zylann sobre memoria en regiones editadas).
- Las fuentes de practicantes están divididas en LOD (Transvoxel vs SN), pero no se encontró ningún practicante que recomiende MC puro frente a SN para un proyecto nuevo de terreno editable.

### Gaps
- No se encontró ningún benchmark de estos algoritmos en hardware móvil real (ARM, WebAssembly/WebGL). Todas las cifras son de escritorio x86.
- No se pudo confirmar qué mesher usa Voxel Plugin 2 (docs y Discord no accesibles). El uso de MC+Transvoxel solo está confirmado para la versión legacy.
- No se localizaron los posts de Medium de bonsairobo; su posición se deduce de sus repos.
- No se hallaron charlas GDC accesibles sobre el tema en esta sesión.

## 3. Cifras de benchmark concretas

### Takeaway
La cifra más sólida es la de fast-surface-nets: ~20 millones de triángulos/s en un núcleo; y los benchmarks de building-blocks dan ~0,17 ms para un chunk 16³ y ~1,2 ms para 32³ con Surface Nets en un i5 de 2014. Para MC vs SN solo hay la relación cualitativa de 0fps (~½ de facetas, ~2× velocidad a alta complejidad).

### Cited Findings
- `fast-surface-nets`: "genera unos 20 millones de triángulos por segundo en un único núcleo de un Intel Core i7 a 2,5 GHz". El README no da ns por vóxel. — [fast-surface-nets-rs README](https://github.com/bonsairobo/fast-surface-nets-rs)
- Factores de rendimiento declarados: tablas de lookup pequeñas, aritmética vectorial SIMD vía `glam`, strides linealizados precomputados, `get_unchecked` en los bucles internos, y buffer de salida reutilizable (`SurfaceNetsBuffer`) para evitar reasignaciones. — [fast-surface-nets-rs `lib.rs`](https://github.com/bonsairobo/fast-surface-nets-rs/blob/main/src/lib.rs)
- building-blocks v0.7.0 (Intel i5-4590 3,3 GHz, Rust 1.52, thin LTO, un hilo), valor central de criterion:

| Lado del chunk | `surface_nets_sine_sdf` | `greedy_quads_terrace` | `height_map_plane` |
|---|---|---|---|
| 8 | 15,95 µs | 9,45 µs | 0,73 µs |
| 16 | 167,4 µs | 53,5 µs | 2,84 µs |
| 32 | 1,183 ms | 389,6 µs | 11,85 µs |
| 64 | 9,955 ms | 3,058 ms | 49,96 µs |

  — [building-blocks releases](https://github.com/bonsairobo/building-blocks/releases)
- building-blocks v0.5.0 (mismo hardware, Rust 1.49): surface nets 12,58 µs (8), 147,4 µs (16), 1,095 ms (32), 9,540 ms (64). — [building-blocks releases](https://github.com/bonsairobo/building-blocks/releases)
- `lto = "thin"` en el perfil release puede acelerar el mallado hasta 2×. — [building-blocks README](https://github.com/bonsairobo/building-blocks)
- 0fps: fragmento de una fila de la tabla del artículo con los números "3 · 93.31 · 392 · 47.72", sin etiquetas de columna recuperables. — [0fps (solo fragmento)](https://0fps.net/2012/07/12/smooth-voxel-terrain-part-2/)
- Contexto GPU (no juegos): un estudio compara MC con VESTA en GPU con tiempos de ~0,6–1,4 ms para mallas pequeñas y ~20–110 ms para grandes. — [arXiv 1501.06364 (solo fragmento)](https://arxiv.org/pdf/1501.06364)

### Inferences
- Derivado de la tabla de building-blocks v0.7.0 (cálculo propio, suponiendo que "lado" es el número de vóxeles por eje): 167,4 µs / 16³ ≈ **41 ns/vóxel**; 1,183 ms / 32³ ≈ **36 ns/vóxel**; 9,955 ms / 64³ ≈ **38 ns/vóxel**. Es el coste con un SDF senoidal muy "lleno de superficie", un caso pesimista frente a terreno real donde la mayoría de celdas no cruzan la superficie.
- building-blocks es anterior a `fast-surface-nets`; la crate extraída probablemente es igual o más rápida, pero no hay cifra por vóxel publicada en lo consultado.
- Extrapolación gruesa a móvil (no medida): suponiendo un núcleo ARM de gama media 2–4× más lento que el i5-4590 y WASM con penalización adicional, un chunk 16³ quedaría en ~0,3–1 ms y uno 32³ en ~2,5–7 ms. Esto sugiere 16³ como tamaño seguro para remallar varios chunks por frame tras una excavación, y mover el mallado a un worker si se usa 32³.
- Greedy meshing cúbico es ~3× más rápido que SN por chunk en la misma librería (53,5 vs 167,4 µs a 16³), cota de lo que se "paga" por tener terreno suave.

### Gaps
- La tabla completa de 0fps (ms, vértices, caras por forma de prueba para MC / MT / SN) no se pudo recuperar.
- El objetivo pedía "ns por vóxel de fast-surface-nets": no existe tal cifra publicada en el README; solo la de triángulos/s. Los ns/vóxel de arriba son derivados de building-blocks.
- No se encontraron benchmarks públicos de Transvoxel (godot_voxel), de DC con QEF SIMD (Gildea), ni comparativas de conteo de triángulos MC vs SN vs DC sobre el mismo terreno.

## 4. ¿Cómo se manejan las costuras entre chunks (padding, bordes compartidos) y entre LODs?

### Takeaway
A igual resolución la solución es universal y simple: cada chunk muestrea un borde de padding copiado de sus vecinos y una convención decide quién genera las caras del borde. Lo difícil son las costuras entre **LODs distintos**: Transvoxel las resuelve con celdas de transición; para métodos duales no hay solución canónica (skirts, solapamiento, re-ejecutar el algoritmo sobre la frontera).

### Cited Findings
- **Surface Nets (fast-surface-nets)**: chunk 16³ con 1 vóxel de padding → array 18×18×18; "no se generan caras en las fronteras positivas del chunk", de modo que chunks adyacentes encajan sin costura; el padding debe copiarse de los vecinos; los vértices salen en coordenadas locales del array y hay que trasladarlos por el offset del chunk. La feature `eval-max-plane` cambia si se evalúan caras en el plano máximo. — [fast-surface-nets-rs README](https://github.com/bonsairobo/fast-surface-nets-rs); [`lib.rs`](https://github.com/bonsairobo/fast-surface-nets-rs/blob/main/src/lib.rs)
- **Métodos duales en general**: para alinear los vértices entre chunks hay que desplazar los puntos de muestreo de cada chunk medio lado de celda en las direcciones negativas; el cosido de LOD es más difícil con este esquema. — [GameDev.net, surface nets LOD chunk structure (solo fragmento)](https://gamedev.net/forums/topic/719387-surface-nets-lod-chunk-structure)
- **Transvoxel en godot_voxel**: las mallas de transición cosen bloques de distinto LOD; pueden quedar pequeños escalones, que se corrigen en el vertex shader con `CUSTOM0` (posición secundaria + máscaras) y un uniforme `u_transition_mask` de 6 bits (−X, X, −Y, Y, −Z, Z) que marca los lados con vecino de menor resolución; los vértices de transición inactivos se escalan a cero (triángulos degenerados) para evitar draw calls separados. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- Dificultad práctica de Transvoxel señalada por Zylann: necesita manipulación rápida del index buffer o muchas más mallas. Alternativas que probó/citó: **skirts de marching squares** (como la implementación de Ogre; "un comienzo razonable") y el método atribuido a No Man's Sky de **solapar bloques vecinos a un isonivel más bajo**, que con Transvoxel le causó Z-fighting frecuente. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- **Dual Contouring**: hay que rellenar las grietas entre chunks creando una malla de "seam". — [Nick Gildea, dual contouring chunked terrain (solo fragmento)](https://ngildea.blogspot.com/2014/09/dual-contouring-chunked-terrain.html). Un proyecto derivado indica que las costuras "se manejan fácilmente re-ejecutando DC sobre los puntos de borde de cada vecino". — [Tsarpf/procgen (solo fragmento)](https://github.com/Tsarpf/procgen)
- **CMS** evita el parcheo de grietas en resolución adaptativa y mantiene las celdas independientes añadiendo los rasgos vivos sobre las caras. — [Ho et al. 2005](https://www.csie.ntu.edu.tw/~cyy/publications/papers/Ho2005CMS.pdf)
- **LOD en godot_voxel**: LOD0 es el de máximo detalle; cada LOD duplica el tamaño de bloque y de vóxel manteniendo la resolución del bloque; con bloque 16 los límites óptimos son 256 (4 LODs), 512 (5), 1024 (6). El fundido entre LODs (`lod_fade_duration`, discard con hash) provoca auto-sombreado ruidoso en los shadow maps. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Edición y LOD**: solo los vóxeles de LOD0 son plenamente editables, de modo que la edición se limita a un radio alrededor del jugador salvo en "full load mode", cuya memoria crece con el número de chunks editados. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **building-blocks**: `ChunkTree` (octree) usable como clipmap con eventos de split/merge y un trait `ChunkDownsampler` para generar LOD N+1 desde LOD N. — [bonsairobo/building-blocks](https://github.com/bonsairobo/building-blocks)

### Inferences
- Consecuencia para edición: con padding de 1 vóxel, modificar un vóxel en el borde de un chunk obliga a remallar también hasta 7 vecinos (cara, arista, esquina). El sistema de "dirty chunks" debe marcar todos los chunks cuyo volumen con padding intersecta la AABB de la edición, o aparecerán grietas temporales.
- Si además se calculan normales por diferencias centrales, se necesita en la práctica un borde de muestras más amplio que para solo posiciones (MC/Transvoxel suelen usar padding asimétrico mín 1 / máx 2); con flat shading este requisito desaparece. (Los valores exactos de padding de godot_voxel no se pudieron verificar.)
- Para un juego móvil con mundo acotado, la estrategia más barata es **un solo LOD + distancia de visión corta + niebla**, evitando por completo el problema de costuras entre LODs; si hace falta LOD, los skirts son la solución de menor coste de ingeniería con SN y sus defectos se disimulan bien con estética low-poly.
- La convención "no generar caras en la frontera positiva" equivale a que cada quad pertenece al chunk que contiene la arista de rejilla que lo origina; por eso no hay geometría duplicada ni Z-fighting entre chunks.

### Gaps
- No se pudo leer cómo selecciona Gildea los nodos del octree para el seam ni sus cifras.
- No se pudo abrir el issue de building-blocks enlazado desde GameDev.net sobre cosido de LOD con Surface Nets.
- Valores de padding por mesher en godot_voxel (página `meshers` devolvió 404) sin verificar.
- Detalle de las celdas de transición de Transvoxel (9 muestras en la cara de alta resolución, etc.) no verificable por bloqueo de transvoxel.org.

## 5. ¿Cómo se asignan normales y materiales por vértice?

### Takeaway
Normales: gradiente del SDF por diferencias finitas (centrales, interpoladas al vértice) o, para low-poly, normales de cara calculadas en el fragment shader. Materiales: o un id de material por vóxel (simple, sin degradados) o índices+pesos empaquetados por vértice (hasta 4 texturas) con texture arrays y mapeo triplanar, ya que los meshers suaves no generan UVs.

### Cited Findings
- **Normales en fast-surface-nets**: gradiente del SDF por diferencias centrales en las esquinas del cubo, interpolado bilinealmente a la posición del punto de superficie dentro del cubo; deliberadamente **no normalizadas** ("eso se hace más eficientemente en la GPU"). — [fast-surface-nets-rs `lib.rs`](https://github.com/bonsairobo/fast-surface-nets-rs/blob/main/src/lib.rs)
- building-blocks ofrece la opción de estimar normales con el SDF en lugar de flat shading. — [building-blocks (solo fragmento)](https://github.com/bonsairobo/building-blocks)
- **Flat shading**: normal = producto vectorial de `dFdx`/`dFdy` en el fragment shader, manteniendo vértices compartidos. — [godot_voxel smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Normalmaps de detalle para LOD lejano** (godot_voxel): normales por diferencias hacia delante (4 muestras de SDF), compresión octaédrica a 2 bytes/píxel, atlas de tiles por celda; es costoso, se recomienda empezar en LOD 2 con tiles de 4–16, y en GPU no refleja los vóxeles editados. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **UVs**: los meshers suaves no proporcionan UVs → mapeo triplanar (proyección en X, Y, Z mezclada por un parámetro de nitidez). También se puede texturizar proceduralmente en el shader a partir de normal o altura, sin datos por vóxel. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Formato "Single"**: un índice de 8 bits por vóxel (256 texturas); no puede representar degradados, la pintura no tiene falloff. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Formato "Mixel4"**: hasta 4 texturas por vóxel con canales `INDICES` y `WEIGHTS` de 16 bits (4 bits por textura), máximo 16 texturas; los índices no deben repetirse dentro de un vóxel; más pesado que Single. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Datos en la malla**: por cada celda de marching cubes se eligen las 4 texturas más representadas; `CUSTOM1.x` lleva 4 índices de 8 bits empaquetados y `CUSTOM1.y` 4 pesos; se decodifican en el vertex shader, se muestrean las 4 texturas de un `sampler2DArray` con triplanar y se normalizan los pesos. Mezclar más de 4 texturas en un vóxel puede dar artefactos (raros según la doc). — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Almacenamiento del SDF**: cuantizado a 8 bits (rango −10..10, paso ~0,078) o 16 bits por defecto (−500..500, paso ~0,015), o float de 32 bits; las distancias lejos de la superficie se hacen clamp para que los chunks uniformes se optimicen y las ediciones sean locales; 8 bits da resultados "blocky" a LODs altos. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Alternativa (Roblox, Zeux SIGGRAPH 2020)**: cada vértice tiene un material; se muestrean las texturas de 3 materiales y se mezclan por coordenadas baricéntricas. — [zeux.io, diapositivas SIGGRAPH 2020 (solo fragmento)](https://zeux.io/data/siggraph2020.pdf)
- Aviso de implementación: los índices de material no deben interpolarse entre la etapa de geometría y la de fragmento (usar atributos `flat`). — [Tuntenfisch/Voxels (solo fragmento)](https://github.com/Tuntenfisch/Voxels)
- feldspar usa mapeo **biplanar** y mezcla de materiales. — [ficha de feldspar (solo fragmento)](https://awesome.ecosyste.ms/projects/github.com%2Fbonsairobo%2Ffeldspar)

### Inferences
- Para low-poly en móvil la combinación más barata es: **id de material por vóxel (8 bits) → color plano por vértice o por triángulo desde una paleta**, sin texturas, sin triplanar (9–12 muestreos de textura por píxel con 4 materiales triplanares es caro en GPUs móviles) y normal de cara por derivadas. El material del vértice de SN puede tomarse del vóxel sólido más cercano entre las 8 esquinas de la celda (o el más frecuente).
- Si se quiere color uniforme por faceta (look low-poly "puro") hay que usar interpolación `flat` del color (convención de provoking vertex) o duplicar vértices; duplicar triplica aproximadamente el número de vértices respecto a la malla indexada.
- En Surface Nets el vértice no está sobre una arista de la rejilla sino dentro de la celda, así que los esquemas de material "por arista" de MC/Transvoxel no se trasladan directamente; elegir por celda es lo natural.
- Guardar SDF en 8 bits (+8 bits de material = 2 bytes/vóxel) es suficiente si no hay LODs lejanos, que es donde la doc de godot_voxel sitúa los problemas de 8 bits.

### Gaps
- No se pudo verificar el esquema de texturizado original del paper de Lengyel (Zylann dice que el suyo difiere).
- No se encontró descripción primaria de cómo feldspar asigna pesos de material por vértice.
- No se pudo leer la presentación de Zeux más allá del fragmento.

## 6. Problemas conocidos (pitfalls)

### Takeaway
Cada familia tiene su defecto característico: MC → ambigüedades y slivers; Surface Nets/DC → vértices non-manifold y pérdida de rasgos más finos que una celda; DC → QEF mal condicionado, vértices fuera de celda y auto-intersecciones; todos → artefactos por cuantización del SDF y por ediciones que rompen la propiedad de distancia.

### Cited Findings
- **Ambigüedad en MC**: MC tiene casos ambiguos — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24); "la configuración de signos no determina de forma única la topología dentro de una celda". — [Manson & Schaefer (solo fragmento)](https://people.engr.tamu.edu/schaefer/research/iso_simplicial.pdf)
- **Coste oculto de MC**: patrones de cómputo costosos, incluyendo intersecciones de arista repetidas si no se cachean. — [arXiv 2401.14906 (solo fragmento)](https://arxiv.org/pdf/2401.14906)
- **Non-manifold en métodos de un vértice por celda**: DC produce geometría non-manifold ante configuraciones de signo ambiguas (arista compartida por más de dos polígonos, o entorno de vértice que no es un disco). — [Schaefer et al., Manifold DC (solo fragmento)](https://people.engr.tamu.edu/schaefer/research/dualsimp_tvcg.pdf)
- **Rasgos finos**: para representar rasgos muy finos estos métodos requieren que un vértice de la rejilla quede dentro de la superficie y otro adyacente fuera; el test de signo produce como mucho un vértice por arista de rejilla, limitando la frecuencia de salida a la resolución de la rejilla. — [Crane et al., subgrid marching (solo fragmento)](https://www.cs.cmu.edu/%7Ekmcrane/Projects/SubgridMarching/SubgridMarchingTets.pdf)
- **QEF**: caso de rango deficiente (superficies planas o aristas) requiere tratamiento especial; el "mass point" lo mejora; el solver QR es estable pero caro (~150 operaciones por fusión frente a ~10). — [Schaefer & Warren (solo fragmento)](https://people.eecs.berkeley.edu/%7ejrs/meshpapers/SchaeferWarren2.pdf)
- **DMC de Schaefer-Warren**: auto-intersecciones cuando las celdas duales no son convexas. — [Schaefer & Warren, DMC](https://people.engr.tamu.edu/schaefer/research/dmc.pdf)
- **DMC de Nielson**: quedan aristas non-manifold cuando la superficie forma un túnel entre dos celdas. — [Zint et al. 2021 (solo fragmento)](https://link.springer.com/article/10.1007/s00371-021-02139-w)
- **Cuantización del SDF**: los valores leídos de un buffer cuantizado son ligeramente imprecisos; con 8 bits los gradientes se encogen respecto al tamaño de chunk en LODs altos y el resultado es blocky; escribir valores por encima del rango de clamp no tiene efecto. — [godot_voxel smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Transvoxel**: escalones pequeños en las costuras (mitigados por shader); máx. 16 texturas y 4 mezclas por vértice en Mixel4; fundido de LOD con artefactos de sombra. — [smooth_terrain.md](https://github.com/Zylann/godot_voxel/blob/master/doc/source/smooth_terrain.md)
- **Triangulación de quads en métodos duales**: una diagonal fija produce mala calidad; usar la diagonal más corta. — [fast-surface-nets-rs `lib.rs`](https://github.com/bonsairobo/fast-surface-nets-rs/blob/main/src/lib.rs); [DTU (solo fragmento)](https://people.compute.dtu.dk/janba/gallery/polygonization.html)
- **Evaluación independiente de celdas**: en DC las celdas no pueden evaluarse de forma independiente (dificulta paralelizar y remallar parcialmente); CMS elimina esa dependencia. — [godot_voxel issue #24](https://github.com/Zylann/godot_voxel/issues/24)
- **Estabilidad temporal**: existe trabajo reciente (2025) específicamente sobre extracción de malla temporalmente suave para escenas procedurales, señal de que el "popping" de vértices al cambiar el campo sigue siendo un problema abierto. — [arXiv 2509.13306](https://arxiv.org/html/2509.13306v1)

### Inferences
- En Surface Nets el caso non-manifold típico son dos superficies que se tocan en una misma celda (p. ej. dos túneles separados por menos de un vóxel): el único vértice de la celda "pellizca" ambas hojas. Visualmente apenas se nota, pero afecta a (a) físicas/colisión basadas en la malla, (b) simplificación o cálculo de normales suaves. Con flat shading y colisión contra el propio campo de vóxeles/SDF, el problema es en gran parte irrelevante.
- Pitfall específico de terreno destruible: las brochas de excavar/construir que escriben densidades arbitrarias (suma/resta, clamp) degradan la propiedad de distancia del SDF; las posiciones de vértice siguen siendo válidas (solo dependen del cruce por cero local), pero los gradientes para normales y el LOD por downsampling empeoran. Mitigación habitual: brochas definidas como SDF analítico combinadas con `min`/`max` (unión/resta CSG) y clamp al rango de cuantización.
- Paredes más finas que ~1–2 vóxeles desaparecen o se agujerean en todos los métodos basados en signo; hay que limitar el radio mínimo de la brocha o imponer un grosor mínimo por diseño.
- Vértices de SN casi coincidentes (cruces muy cerca de una esquina) generan triángulos degenerados/slivers, aunque mucho menos que MC porque el centroide promedia varios cruces.
- En DC, el fallo clásico es el vértice que el QEF coloca fuera de su celda (picos/"spikes"); las soluciones habituales son clamp a la celda, regularización hacia el mass point o caer a la posición de Surface Nets — otra razón por la que SN se considera el "caso degenerado estable" de DC. (Conocimiento general, no verificado aquí.)

### Gaps
- No se encontró fuente primaria accesible que documente específicamente los vértices non-manifold en *Naive Surface Nets* para juegos (la evidencia citada es de DC, que comparte conectividad). El README de fast-surface-nets no menciona el tema.
- Las experiencias de Gildea con inestabilidad del QEF y simplificación por clustering no se pudieron leer.
- No se halló documentación de pitfalls específicos de WebGL/WASM (límites de índices de 16 bits, coste de subida de buffers) en las fuentes consultadas.
