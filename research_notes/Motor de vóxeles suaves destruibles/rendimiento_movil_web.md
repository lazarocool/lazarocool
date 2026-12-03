# Rendimiento de motores de vóxeles en navegadores móviles (WebGL2 / WebGPU), estado a 2026

> Nota metodológica: en esta sesión la red solo permitía buscar y abrir GitHub. No se pudieron abrir directamente developer.mozilla.org, caniuse.com, web.dev, 0fps.net, discourse.threejs.org, developer.playcanvas.com ni arxiv.org. La guía "WebGL best practices" de MDN sí se leyó completa desde su fuente en GitHub (mdn/content). Los datos marcados **[fragmento]** proceden solo del resumen de un resultado de búsqueda, no de la lectura de la página completa: conviene verificarlos antes de citarlos como definitivos. Lo que aparece en "Inferencias" es razonamiento propio o conocimiento general no verificado con fuente en esta sesión.

## 1. Números concretos: presupuestos de triángulos / draw calls / vértices en WebGL2 para gama media, y coste de mallar un chunk de 16³ o 32³ en JS frente a WASM

### Takeaway
No existe una cifra canónica: las reglas publicadas convergen en ~100-200 draw calls y del orden de 100 000 triángulos visibles como objetivo conservador para 60 fps en móvil, y coinciden en que el cuello de botella suele ser draw calls y fill-rate (resolución), no el número de triángulos. Para el mallado no encontré ningún benchmark publicado JS-vs-WASM de un chunk 16³/32³; las referencias nativas sitúan un chunk de 32³ muy por debajo de 1 ms (0,05-0,45 ms), lo que sugiere pocos milisegundos en JS dentro de un worker.

### Cited Findings
**Presupuestos de render**
- PlayCanvas (documentación oficial): 100-200 draw calls es un objetivo aproximado para móviles de gama baja **[fragmento]** — [PlayCanvas Optimization Guidelines](https://developer.playcanvas.com/user-manual/optimization/guidelines/)
- Regla empírica en el foro de three.js, tomada de la guía de Oculus Quest: 50-100 draw calls y 50 000-100 000 triángulos o vértices por frame para 60-90 fps en móvil; el propio autor la califica de "just a guess" **[fragmento]** — [three.js forum: scene optimization](https://discourse.threejs.org/t/three-scene-optimization-texture-size-calculation-in-gpu-compression-merge-meshes-what-the-limits/23972)
- Un hilo del foro de three.js observó que 2000 draw calls iban fluidas a 60 fps al reducir la ventana a 1/3 de la pantalla, es decir, el límite era el fill-rate y no las llamadas **[fragmento; atribución del hilo no confirmada]** — [three.js forum: Performance issue due to Fill rate](https://discourse.threejs.org/t/performance-issue-due-to-fill-rate/9019)
- Una guía (blog, no autoritativa) recomienda bajar la resolución del canvas al 60-75 % de la nativa multiplicando devicePixelRatio por 0,5-0,7 **[fragmento]** — [Abratabia: Improving WebGL Performance on Mobile](https://www.abratabia.com/mobile-browser-performance/webgl-mobile-performance.php)
- MDN: mover trabajo al vertex shader porque el fragment shader se ejecuta muchas más veces; la iluminación por vértice puede bastar; para mallas con más vértices que píxeles, usar LOD — [MDN WebGL best practices (fuente en GitHub)](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- MDN: agrupar el trabajo en menos llamadas de dibujo más grandes y usar atlas de texturas para no cambiar de textura entre draws — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- MDN: WebGL no permite consultar la VRAM máxima; hay que estimar el uso propio, presupuestar de forma conservadora y ofrecer ajustes de calidad más bajos — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)

**Coste de mallado (referencias nativas; no hay benchmark web equivalente)**
- Binary greedy meshing (C++, vóxeles cúbicos): 50-200 µs por chunk; media de 74 µs en un hilo y 108 µs en thread pool en un Ryzen 3800X; chunks de hasta 64³ incluyendo vecinos (62 vóxeles útiles por lado) — [cgerikj/binary-greedy-meshing](https://github.com/cgerikj/binary-greedy-meshing)
- Surface Nets en C++ (build Release, un núcleo): 0,45 ms para un chunk de 32³, produciendo 3698 triángulos **[fragmento]** — [viiez/ngine PR #12](https://github.com/viiez/ngine/pull/12)
- isomesh (Rust): Surface Nets a 256³ bajó de 693,8 ms a 162,7 ms tras optimizar; Surface Nets gana a Marching Cubes en 16³, 24³ y 32³ en un Zen 3 **[fragmento]** — [Ladvien/isomesh](https://github.com/Ladvien/isomesh)
- block-mesh-rs: greedy_quads genera la misma malla con 1/3 de los quads, pero tarda ~3 veces más que el método simple de caras visibles **[fragmento]** — [bonsairobo/block-mesh-rs](https://github.com/bonsairobo/block-mesh-rs)
- Paper de 2020 sobre visualización en navegador: el motor JS de Firefox es de media 4,4x más lento que el código nativo en Marching Cubes, y en Chrome el rendimiento de WebAssembly está a la par del de su JavaScript **[fragmento]** — [arXiv 2009.03254](https://arxiv.org/pdf/2009.03254)
- Evidencia general JS vs WASM contradictoria: un autor midió WASM ~3x más rápido que JS con objetos, pero JS con typed arrays y workers 1,26x más rápido de media que WASM **[fragmento]** — [dev.to: I tried to beat WebAssembly with Node.js](https://dev.to/sfundomhlungu/i-tried-to-beat-webassembly-with-nodejs-499o)
- Una guía de esculpido de terreno fija como objetivo de diseño (no medición) < 4 ms por chunk para Marching Cubes en GPU en navegador **[fragmento]** — [Cinevva: terrain sculpting brushes](https://app.cinevva.com/guides/terrain-sculpting-brushes)
- WASM SIMD de ancho fijo: soportado en Safari iOS desde 16.4 (27 de marzo de 2023) y en Chrome desde la versión 91 (Chrome Android replica al de escritorio); "relaxed SIMD" no está soportado en Safari iOS hasta al menos la 26.6 **[fragmento]** — [caniuse wasm-simd](https://caniuse.com/wasm-simd), [MDN browser-compat-data](https://redirect.github.com/mdn/browser-compat-data/blob/main/webassembly/fixed-width-SIMD.json), [caniuse relaxed SIMD](https://caniuse.com/wf-wasm-simd-relaxed)

### Inferences
- Extrapolando (nativo 0,45 ms para Surface Nets 32³; JS ~2-5x más lento que nativo; núcleo de móvil de gama media ~2-4x más lento que un Zen 3 de escritorio), un chunk de 32³ de malla suave en JS con typed arrays debería costar del orden de 2-10 ms en un worker de móvil, y uno de 16³ unas 8 veces menos (< 1-1,5 ms). Es una estimación, no una medición: hay que medirla en el dispositivo objetivo con `performance.now()`.
- Dado que la evidencia JS-vs-WASM es mixta (paridad en Chrome para Marching Cubes; JS con typed arrays a veces por delante), y que el objetivo es un único HTML sin build, JS plano con typed arrays en un worker es la opción razonable. WASM + SIMD solo compensa si el perfilado muestra que el mallado es el cuello de botella; además exigiría incrustar el binario (p. ej. en base64) en el HTML.
- Para mallas suaves/low-poly, Surface Nets produce menos vértices que Marching Cubes (un vértice por celda activa frente a hasta 5 triángulos por celda), lo que reduce tanto el coste de mallado como el de subida a GPU; es coherente con el resultado de isomesh.
- Un presupuesto de partida prudente para gama media en WebGL2 sería: ≤ 100-150 draw calls, ~100 000-300 000 triángulos visibles tras culling, y resolución de render limitada (ver sección 4). Las fuentes discrepan mucho en triángulos (desde 100 000 hasta "un par de millones" en blogs), lo que indica que el límite real lo marcan fill-rate y draw calls.

### Gaps
- No encontré ningún benchmark publicado de mallado 16³/32³ en JS frente a WASM (ni con SIMD) en navegador, y menos aún en móvil. Los tiempos de 0fps.net (benchmarks JS de culled/greedy/monotone de 2012) no se pudieron leer: el host estaba bloqueado.
- No hay cifras de fabricantes (ARM/Qualcomm/Apple) específicas de presupuesto de triángulos para WebGL en gama media; las cifras citadas son reglas empíricas de foros y documentación de motores.
- No hallé medidas del coste de `postMessage` con transferibles ni del coste de `bufferData` por tamaño en móviles.

## 2. Estado de WebGPU en 2026 en Chrome Android e iOS Safari, y qué habilita

### Takeaway
WebGPU está activado por defecto en Chrome Android desde la versión 121 (Android 12+, GPUs ARM/Qualcomm/Intel) y en Safari desde iOS/iPadOS 26; Firefox Android sigue detrás de un flag. Aun así la cobertura no es universal (Android < 12, Samsung Xclipse y otras GPUs "TBD", iPhones que no actualicen a iOS 26), así que WebGL2 debe ser la ruta base y WebGPU una mejora opcional.

### Cited Findings
- Chromium en Android: soportado desde Chrome 121 en Android 12+ con GPUs ARM/Qualcomm/Intel; Imagination desde Chrome 139 con Android 16+; Samsung Xclipse y "otras" figuran como TBD — [gpuweb wiki: Implementation Status](https://github.com/gpuweb/gpuweb/wiki/Implementation-Status)
- Safari: "WebGPU is supported and enabled by default" desde la versión 26 en macOS, iOS/iPadOS y visionOS — [gpuweb wiki: Implementation Status](https://github.com/gpuweb/gpuweb/wiki/Implementation-Status)
- Firefox Android: desactivado por defecto, detrás de flag (`gfx.webgpu.ignore-blocklist` en Beta/Nightly); Mozilla "expects to do work on Android in 2026". En escritorio: Windows desde Firefox 141, macOS Apple Silicon desde 145/147 — [gpuweb wiki: Implementation Status](https://github.com/gpuweb/gpuweb/wiki/Implementation-Status)
- caniuse lista Safari 26.0-26.2 como soporte parcial y Chrome para Android 143 como soportado **[fragmento]** — [caniuse webgpu](https://caniuse.com/webgpu)
- web.dev publicó "WebGPU is now supported in major browsers" (título confirmado; contenido no leído por bloqueo de red) — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers)
- Chrome 146 (notas publicadas el 25 de febrero de 2026) incorpora el modo de compatibilidad de WebGPU sobre OpenGL ES 3.1, opt-in mediante `navigator.gpu.requestAdapter({ featureLevel: "compatibility" })`; empieza por Android y apunta a hardware antiguo sin Vulkan. Es un subconjunto: las apps de modo compatibilidad son también apps WebGPU Core válidas **[fragmento]** — [Chrome: New in WebGPU 146](https://developer.chrome.com/blog/new-in-webgpu-146), [Intent to Ship: WebGPU Compatibility mode](https://groups.google.com/a/chromium.org/g/blink-dev/c/N3RlLGCOTJ4/m/loneRTlPBwAJ)
- Qué habilita, mallado en GPU: un proyecto WebGPU muestrea ruido en una textura 3D, ejecuta marching cubes en compute, rellena un buffer de vértices pre-dimensionado y dibuja con una llamada indirecta, de modo que la CPU nunca lee el tamaño de la malla **[fragmento]** — [rgerd/silk-clouds](https://github.com/rgerd/silk-clouds)
- Estructura típica: pase de compute que marca vóxeles activos, prefix sum en GPU y compactación para calcular offsets, luego generación de triángulos que escribe los argumentos indirectos **[fragmento]** — [Twinklebear/webgpu-experiments](https://github.com/Twinklebear/webgpu-experiments), [conorpo/marching-cubes-webgpu](https://github.com/conorpo/marching-cubes-webgpu)
- En el estudio de 2020, el rendimiento de WebGPU fue comparable al de Vulkan nativo, algo más lento en datasets pequeños por la capa de mapeo **[fragmento]** — [arXiv 2009.03254](https://arxiv.org/pdf/2009.03254)
- En nativo, el renderizado de referencia para vóxeles usa vertex pulling y dibuja todos los chunks en una sola llamada con glMultiDrawElementsIndirect — [cgerikj/binary-greedy-meshing](https://github.com/cgerikj/binary-greedy-meshing)

### Inferences
- Para un prototipo de un solo HTML, WebGPU no es necesario para llegar a 60 fps con un mundo pequeño; su valor real está en el mallado por compute (sin ida y vuelta a CPU) y los draws indirectos. Pero un motor destruible necesita los datos de vóxel en CPU de todos modos (colisiones, edición), lo que reduce la ventaja del mallado en GPU.
- Detección recomendada: `if (navigator.gpu) { adapter = await navigator.gpu.requestAdapter() }` y caer a WebGL2 si falta o devuelve null. No asumir WebGPU por el user agent.
- El "soporte parcial" de caniuse para Safari 26.0-26.2 sugiere probar en dispositivo real antes de depender de funciones concretas.

### Gaps
- No pude confirmar cuota real de usuarios móviles con WebGPU utilizable (el porcentaje global de caniuse no se pudo leer).
- No encontré si el modo de compatibilidad está ya activo por defecto en Chrome Android estable más allá de febrero de 2026, ni sus límites exactos (p. ej. `maxStorageBuffersPerShaderStage`) en móviles.
- No encontré datos de rendimiento de compute shaders de mallado en móviles de gama media, ni confirmación de `multiDrawIndirect` en WebGPU móvil.

## 3. ¿Es fiable calcular normales planas con derivadas en espacio de pantalla (dFdx/dFdy) en GPUs móviles?

### Takeaway
En WebGL2 `dFdx`/`dFdy` forman parte del lenguaje (GLSL ES 3.00), así que la disponibilidad no es el problema; el riesgo está en la precisión: hay que derivar una posición en `highp`, porque `mediump` (float16) produce corrupción visible en móviles. La alternativa `flat` evita duplicar vértices pero puede ser cara en backends con convención de primer vértice (Metal/D3D vía ANGLE), salvo usando la extensión `WEBGL_provoking_vertex`.

### Cited Findings
- La extensión `OES_standard_derivatives` (que aporta dFdx/dFdy) solo es necesaria en contextos WebGL1 **[fragmento]** — [MDN OES_standard_derivatives](https://developer.mozilla.org/en-US/docs/Web/API/OES_standard_derivatives)
- Precisiones: en ESSL 3.00 `highp` es float32 (precisión relativa 2^-24); `mediump` es float16 (2^-10 relativa); `lowp` es un tipo fijo de 10 bits en (-2, 2) — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- MDN: `mediump` puede causar corrupción visible en móviles aunque en escritorio se vea bien; en fragment shaders de WebGL1 `highp float` es opcional y hay que comprobar `GL_FRAGMENT_PRECISION_HIGH` — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- MDN: un `int` de 32 bits que pase entre shaders en ESSL 3.00 debe declararse `highp`; si no, puede funcionar en escritorio y fallar en Android — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- MDN sobre `flat`: los primitivos toman el valor del provoking vertex, que en OpenGL es el último; muchos navegadores usan APIs donde es el primero y emular la convención de OpenGL puede ser caro. Si existe `WEBGL_provoking_vertex`, cambiar a `FIRST_VERTEX_CONVENTION_WEBGL` (puede exigir reordenar buffers o shaders) — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- Caso real: una app con sombreado plano iba mucho más lenta en el backend Metal de ANGLE que en OpenGL; quitar todos los calificadores `flat` lo resolvió **[fragmento]** — [Chromium issue 40286880](https://issues.chromium.org/issues/40286880)
- MetalANGLE reescribe el index buffer al vuelo para respetar la convención de último vértice, lo que hace más lentos los draws con flat shading **[fragmento]** — [kakashidinho/metalangle](https://github.com/kakashidinho/metalangle)
- Un desarrollador de Skia observó que el ANGLE de WebKit reservaba muchos buffers (20 000 de 65 KiB) para `drawElements` por la diferencia de provoking vertex entre GL y Metal **[fragmento]** — [skia-discuss: WebGL flat interpolation memory issue](https://groups.google.com/g/skia-discuss/c/52QazX8pNC0/m/pLjUpskQAQAJ)
- Artefactos conocidos de derivadas (hardware antiguo de escritorio, no móvil): signo de `dFdy` invertido al renderizar a textura en ciertas ATI, y bloques negros de 2x2 píxeles en otra tarjeta **[fragmento]** — [Khronos forum: Weird dFdx dFdy on ATI](https://community.khronos.org/t/weird-dfdx-dfdy-on-ati/54650)
- El proyecto Mol* trata el flat shading por derivadas como opcional y lo desactiva si no hay derivadas disponibles **[fragmento]** — [commit de Mol*](https://gitlab.cesnet.cz/madcatxster/molstar/-/commit/d0c0d8e70346342e815e69aacf46ce881ffd2f13)
- Alternativa habitual: calcular normales de cara en CPU y asignarlas por vértice (geometría no indexada) **[fragmento]** — [PlayCanvas forum](https://forum.playcanvas.com/t/accessing-un-interpolated-face-normals/3548)

### Inferences
- Receta razonable para WebGL2 móvil: malla indexada con solo posiciones (y material), `precision highp float;` en el fragment shader, pasar la posición en espacio de vista (o relativa al chunk/cámara, con magnitudes pequeñas) como varying `highp`, y `vec3 n = normalize(cross(dFdx(p), dFdy(p)));`. Mantener las coordenadas pequeñas reduce el error de las diferencias finitas.
- Las derivadas son constantes dentro de un triángulo plano, por lo que el resultado es exactamente plano salvo en bordes de triángulos muy pequeños o casi de canto, donde la resolución de 2x2 píxeles puede dar ruido puntual. En terreno low-poly (triángulos grandes) el riesgo es bajo.
- Las derivadas ahorran memoria (vértices compartidos, sin atributo de normal) a cambio de algo de coste por fragmento; en GPUs tile-based limitadas por fill-rate ese coste se paga por píxel. Si el perfilado muestra el fragment shader como cuello de botella, la opción segura es geometría no indexada con normal de cara empaquetada por vértice, o calcular la iluminación por vértice.
- `flat` es arriesgado precisamente en iOS (Safari usa ANGLE sobre Metal): o se activa `WEBGL_provoking_vertex` con la convención de primer vértice y se ordenan los índices en consecuencia, o es preferible evitarlo.
- La iluminación basada en normal por derivadas no puede hacerse por vértice; si se quiere iluminación por vértice (más barata) hace falta la normal como atributo.

### Gaps
- No encontré ningún informe específico y reciente (2024-2026) sobre artefactos de `dFdx`/`dFdy` en Mali, Adreno o GPUs de Apple; la afirmación de fiabilidad se apoya en la especificación de precisión y no en pruebas de campo.
- No hay mediciones publicadas que comparen en móvil el coste de normales por derivadas frente a normales por vértice.
- No pude verificar la disponibilidad actual de `WEBGL_provoking_vertex` en Safari iOS y Chrome Android.

## 4. Buenas prácticas de proyectos reales de vóxeles web y de las guías de fabricantes de GPU móviles

### Takeaway
Los motores web reales (noa, Divine Voxel Engine) coinciden en el patrón: chunks pequeños, colas priorizadas por distancia, presupuesto de tiempo por frame en milisegundos y mallado en workers. Las guías de GPU móvil (Arm) y de WebGL (MDN) insisten en preservar el early-Z (evitar `discard`), dibujar opacos de delante hacia atrás, limitar la resolución, usar `highp` solo donde hace falta y reducir llamadas y cambios de estado.

### Cited Findings
**noa-engine (Babylon.js)**
- Valores por defecto: `chunkSize` 24; `chunkAddDistance` [2, 2] (horizontal, vertical); `chunkRemoveDistance` [3, 3]; colas limitadas a 50 chunks pendientes de creación y 50 de mallado; `minNeighborsToMesh` 6 — [noa: src/lib/world.js](https://raw.githubusercontent.com/fenomas/noa/master/src/lib/world.js)
- Presupuesto de tiempo: `maxProcessingPerTick` 5 ms y `maxProcessingPerRender` 3 ms; en `render()` solo procesa la cola de mallado de alta prioridad — [noa: src/lib/world.js](https://raw.githubusercontent.com/fenomas/noa/master/src/lib/world.js)
- Orden por tick: primero eliminaciones, luego peticiones de datos, luego mallado; las colas se ordenan por distancia al chunk del jugador (i² + j² + k² por defecto, sustituible con `chunkSortingDistFn`); la cola de mallado solo se reordena tras más de 20 altas — [noa: src/lib/world.js](https://raw.githubusercontent.com/fenomas/noa/master/src/lib/world.js)
- Distancias de carga vertical y horizontal separadas (v0.30), opción `maxRenderRate`, y vía rápida para marcar un chunk como enteramente de un solo tipo de bloque (v0.33) — [fenomas/noa README](https://github.com/fenomas/noa)

**Divine Voxel Engine**
- Mallado, generación y actualizaciones del mundo en paralelo en web workers; SharedArrayBuffer activado por defecto, pero "caused some issues" y puede desactivarse con `useSharedMemory: false` — [Divine-Star-Software/DivineVoxelEngine](https://github.com/Divine-Star-Software/DivineVoxelEngine)
- Las relaciones de culling y oclusión ambiental se precalculan una vez en tablas planas; el bucle caliente de mallado son sobre todo búsquedas en arrays — [DivineVoxelEngine](https://github.com/Divine-Star-Software/DivineVoxelEngine)
- Pipeline fijo por sector: generación, decoración, luz solar, propagación, construcción; Babylon.js es el renderer oficial y los paquetes de three.js y WebGPU no están mantenidos recientemente — [DivineVoxelEngine](https://github.com/Divine-Star-Software/DivineVoxelEngine)

**Workers y memoria compartida**
- SharedArrayBuffer exige aislamiento de origen cruzado (cabeceras COOP y COEP) en Chrome Android desde la versión 88 y en escritorio desde la 92; Firefox desde la 79 también lo exige; se comprueba con `self.crossOriginIsolated` **[fragmento]** — [Chrome: enabling SharedArrayBuffer](https://developer.chrome.com/blog/enabling-shared-array-buffer)
- WebKit añadió soporte de SAB condicionado a COOP/COEP (bug resuelto) **[fragmento]** — [WebKit bug 229559](https://bugs.webkit.org/show_bug.cgi?id=229559)
- Firefox y Safari no tenían el mecanismo `COEP: credentialless` (datos de 2021-2022) **[fragmento]** — [StackBlitz: cross-browser COOP/COEP](https://blog.stackblitz.com/posts/cross-browser-with-coop-coep/)
- Android WebView no soporta COOP y SAB nunca funcionó allí **[fragmento]** — [Chrome: enabling SharedArrayBuffer](https://developer.chrome.com/blog/enabling-shared-array-buffer)

**Formato de vértice**
- Binary greedy meshing: 8 bytes por quad; 4 bytes con x, y, z, ancho y alto de 6 bits cada uno, más 8 bits de tipo de vóxel; el offset del chunk se aplica aparte — [cgerikj/binary-greedy-meshing](https://github.com/cgerikj/binary-greedy-meshing)
- Pyrite empaqueta el vértice completo (posición, id de vóxel, cara, AO) en una palabra de 32 bits: 4 bytes en lugar de 16 **[fragmento]** — [Pyrite: mesh systems and vertex packing](https://shivamkr12.github.io/Pyrite/meshes.html)
- Otro mesher emite vértices uint32 en espacio de chunk y los lleva a espacio de mundo con un uniform por draw **[fragmento]** — [remorses/binary-greedy-meshing](https://github.com/remorses/binary-greedy-meshing)
- Vertex pulling es viable en WebGL2 (lección dedicada) **[fragmento]** — [WebGL2 Fundamentals: pulling vertices](https://webgl2fundamentals.org/webgl/lessons/webgl-pulling-vertices.html)

**Buffers, estado y canvas (MDN)**
- Dibujar desde VAOs estáticos es más rápido que modificarlos en cada draw; activar siempre el atributo 0 como array — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- Evitar en producción `getError()`, `getParameter()`, `checkFramebufferStatus()`, `getBufferSubData()` y `readPixels()` síncrono: bloquean el hilo principal — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- Tamaño de canvas: `ResizeObserver` con `box: "device-pixel-content-box"`; aplicar el cambio de tamaño dentro del bucle de animación, no en el observer (cambiar el tamaño limpia el canvas) — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- Compilar todos los shaders y luego enlazar; usar `KHR_parallel_shader_compile` si existe; no consultar el estado de compilación salvo si falla el enlace — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- `alpha: false` puede ser costoso en algunas plataformas; pedir stencil solo si se usa (coste extra en algunas GPUs de Apple); `DEPTH_COMPONENT16` puede ocupar lo mismo que el de 24 bits — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)
- Borrar objetos con prontitud y manejar `webglcontextlost`, que puede dispararse al quedarse la GPU sin memoria — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)

**GPUs tile-based (Arm Mali)**
- Todas las GPUs Mali son tile-based y sombrean fragmentos en regiones de 16x16 píxeles **[fragmento]** — [Arm: console quality game rendering on mobile](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/console-quality-game-rendering-on-mobile)
- El test early-ZS es mucho más barato que el late-ZS; minimizar `discard`, alpha-to-coverage y escritura de profundidad desde el shader, que fuerzan late-ZS **[fragmento]** — [Arm GPU Best Practices Developer Guide rev. 3.4](https://documentation-service.arm.com/static/67a62b17091bfc3e0a947695?token=)
- Dibujar opacos de delante hacia atrás y minimizar capas transparentes; las transparencias, de atrás hacia delante con escritura de profundidad desactivada **[fragmento]** — [Arm Mali-G78 Performance Counters](https://support.arm.com/documentation/102626/0100/?lang=en), [Arm blog](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/console-quality-game-rendering-on-mobile)
- "Do not rely on the FPK optimization alone. An early ZS test is always more energy-efficient"; Forward Pixel Kill falla con transparencia alfa, late-ZS y triángulos pequeños — [azhirnov/cpu-gpu-arch: ARM-Mali Guide](https://github.com/azhirnov/cpu-gpu-arch/blob/main/gpu/ARM-Mali_Guide.md)
- La guía de Arm contiene la frase "Do not use depth prepass algorithms to remove any fragment overdraw" (fragmento sin contexto completo) **[fragmento]** — [Arm GPU Best Practices Developer Guide rev. 3.4](https://documentation-service.arm.com/static/67a62b17091bfc3e0a947695?token=)
- Usar samplers `mediump`: `highp` puede ir a la mitad de velocidad; el filtrado trilineal cuesta 2x — [azhirnov/cpu-gpu-arch: ARM-Mali Guide](https://github.com/azhirnov/cpu-gpu-arch/blob/main/gpu/ARM-Mali_Guide.md)
- MDN: las GPUs móviles tile-based son sensibles al ancho de banda de memoria; `invalidateFramebuffer` (WebGL2) es especialmente útil en ellas para profundidad/stencil y adjuntos multimuestreados — [MDN WebGL best practices](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/api/webgl_api/webgl_best_practices/index.md)

**Memoria y térmica**
- En iOS no hay un tope fijo: el sistema mata procesos según la presión de memoria; Android tolera varias veces más memoria antes de fallar **[fragmento]** — [WebKit Bugzilla 300782](https://bugs.webkit.org/show_bug.cgi?id=300782), [Apple forums: Browser memory limit on iOS](https://developer.apple.com/forums/thread/741624)
- Informe de octubre de 2025: páginas con WebGL y muchas texturas son terminadas por presión de memoria en iOS y Safari las recarga, a veces en bucle **[fragmento]** — [WebKit Bugzilla 300782](https://bugs.webkit.org/show_bug.cgi?id=300782)
- En Safari `memory.grow()` de WASM no falla: la pestaña se mata y se reabre sin aviso **[fragmento]** — [WebKit Bugzilla 291677](https://bugs.webkit.org/show_bug.cgi?id=291677)
- Redimensionar el canvas WebGL en iOS Safari provocaba fuga de memoria (reportado como corregido en iOS 14.3) **[fragmento]** — [Apple forums 668999](https://developer.apple.com/forums/thread/668999)
- Usuario del foro de Babylon.js: en Chrome Android los fps caen cerca de un 50 % tras un par de minutos (causa no confirmada) y Chrome está limitado a 60 fps **[fragmento]** — [Babylon.js forum: mobile browsers and the 60fps cap](https://forum.babylonjs.com/t/mobile-browsers-and-the-60fps-cap/47582)
- Un proyecto recuperó margen limitando a 25 fps; un comentarista señala que el stutter se nota mucho más que una tasa menor estable **[fragmento]** — [three.js forum: why android device is not good for webgl](https://discourse.threejs.org/t/why-android-device-is-not-good-for-webgl/20878)
- WebKit bug: una escena three.js con `powerPreference: "high-performance"` iba a ~20 fps en un iPhone 12 **[fragmento]** — [WebKit Bugzilla 276959](https://bugs.webkit.org/show_bug.cgi?id=276959)

### Inferences
- Arquitectura recomendada para el prototipo de un solo HTML: worker creado desde un Blob con el código en línea; el worker recibe la densidad del chunk (con borde de 1 vóxel de vecinos), malla con Surface Nets y devuelve `Float32Array`/`Uint16Array` con lista de transferibles (cero copia). SharedArrayBuffer no es práctico: exige cabeceras HTTP COOP/COEP que un HTML abierto desde archivo o un hosting estático simple no envía, y hasta Divine Voxel Engine documenta problemas con él.
- Presupuesto por frame al estilo noa: 3-5 ms en el hilo principal para subir mallas a GPU (p. ej. 1-2 chunks por frame), cola ordenada por distancia al jugador y prioridad absoluta a los chunks editados (la destrucción debe verse en 1-2 frames). Limitar las peticiones en vuelo a los workers para no acumular trabajo obsoleto.
- Chunks de 16³-24³ para terreno destruible: el remallado tras una edición es proporcional al volumen del chunk (y a los vecinos tocados por el borde), mientras que chunks más pequeños suben el número de draw calls; noa usa 24.
- Formato de vértice para malla suave: posiciones cuantizadas a `Uint16`/`Int16` normalizado relativas al chunk (6 bytes + 2 de material/AO = 8 bytes por vértice) e índices `Uint16` (un chunk de 16³-32³ con Surface Nets cabe en 65 536 vértices). Con normales por derivadas no hay atributo de normal. Es inferencia de diseño: las fuentes halladas documentan empaquetado para vóxeles cúbicos, no para mallas suaves.
- Subida a GPU: un VBO/IBO (y VAO) por chunk, reemplazo completo con `bufferData` al remallar (equivale a orphaning) y pool de buffers reutilizables por tamaño para evitar crear/destruir objetos. MDN no da guía concreta sobre `bufferSubData` frente a orphaning, así que conviene medir.
- Culling: frustum por AABB de chunk en CPU (barato con ~100-300 chunks), omitir chunks vacíos o totalmente sólidos, y ordenar los visibles de delante hacia atrás para aprovechar el early-Z. El occlusion culling real (queries) rara vez compensa en un prototipo; el límite de distancia con niebla hace de sustituto.
- En tile-based: nada de `discard`/alpha test en el terreno, sin depth pre-pass (la propia Arm lo desaconseja para eliminar overdraw), `antialias: false` o medir su coste, y resolución de render limitada (DPR efectivo ≤ 1,5-2, con escalado dinámico bajando si el tiempo de frame sube). La resolución es la palanca más eficaz porque el coste de fragmentos crece con el cuadrado del DPR.
- Térmica: diseñar para sostener 60 fps con margen (tiempo de frame bien por debajo de 16,6 ms en frío) y añadir un regulador que reduzca escala de render y distancia de visión cuando la media de frame suba durante varios segundos; pausar el bucle con `visibilitychange`.
- Memoria: con un mundo de, p. ej., 16x8x16 chunks de 16³ a 1 byte por vóxel son ~8 MB de datos, y las mallas a 8 bytes por vértice son pocos MB más; muy por debajo de cualquier umbral problemático en iOS. El riesgo real son canvas a resolución completa, fugas al redimensionar y buffers no liberados.

### Gaps
- No pude leer la guía completa de Arm (solo fragmentos) ni encontré guías equivalentes de Qualcomm Adreno o de Apple sobre GPUs TBDR aplicadas a WebGL; las recomendaciones tile-based se apoyan casi solo en Arm y MDN.
- No pude abrir el hilo del foro de three.js sobre terreno de vóxeles ultraoptimizado en un solo HTML, ni los artículos de 0fps.net.
- No encontré cifras fiables y actuales de límites de memoria por pestaña en iOS Safari ni en Chrome Android: las fuentes dicen que en iOS depende de la presión del sistema, sin número fijo.
- No hallé documentación de voxel.js o sus sucesores, ni de Veloren, con datos de rendimiento aplicables.
- No hay fuente autoritativa sobre throttling térmico en navegadores móviles; solo anécdotas de foros.
- No encontré orientación publicada sobre `bufferSubData` frente a orphaning ni sobre pools de buffers específica de WebGL2 móvil.

## 5. Controles táctiles para un prototipo de exploración en primera/tercera persona en navegador

### Takeaway
El patrón estándar es Pointer Events con `touch-action: none` en el contenedor que recibe los toques y `setPointerCapture` para seguir el dedo fuera del elemento: joystick virtual en la mitad izquierda y arrastre de cámara en la derecha, cada uno identificado por su `pointerId`. Las fuentes encontradas cubren bien el mecanismo básico, pero no confirman que `touch-action` baste para impedir el zoom en iOS Safari.

### Cited Findings
- Sin `touch-action: none`, el manejo táctil del navegador cancela los pointer events del joystick; al fijarlo deja de ocurrir **[fragmento]** — [Medium: Farewell mouse/touch events, welcome pointer events](https://medium.com/@elmarti/farewell-mouse-touch-events-welcome-pointer-events-db36cee48a8a)
- La regla CSS debe ponerse en el contenedor que recibe los toques, no solo en el elemento arrastrado, para que surta efecto **[fragmento]** — [Red Blob Games: making of draggable](https://redblobgames.com/making-of/draggable)
- `setPointerCapture` designa un elemento como destino de los eventos futuros de ese puntero, de modo que el arrastre sigue registrándose aunque el dedo salga del elemento **[fragmento]** — [MDN Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)
- Safari incorporó Pointer Events en 2020 y la captura de puntero en iOS consta como implementada en WebKit (r240634) **[fragmento]** — [WebKit Bugzilla 193917](https://bugs.webkit.org/show_bug.cgi?id=193917)
- Peculiaridad conocida: en iPad con ratón o trackpad conectado los pointer events pueden dejar de llegar mientras los mouse events siguen (estado actual incierto) **[fragmento]** — [WebKit Bugzilla 220196](https://bugs.webkit.org/show_bug.cgi?id=220196)
- Hilos del foro de three.js documentan caídas de frames al hacer scroll en móvil y peor rendimiento en retrato que en apaisado en Android **[fragmento]** — [three.js forum: dropping frame when scrolling](https://discourse.threejs.org/t/threejs-is-dropping-frame-when-scrolling-on-mobile/54444), [three.js forum: portrait mode](https://discourse.threejs.org/t/performance-drop-in-mobile-portrait-mode-android-chrome-firefox/2080)

### Inferences
- Esquema recomendado: canvas a pantalla completa con `touch-action: none; user-select: none; -webkit-user-select: none; -webkit-touch-callout: none;` y `overscroll-behavior: none` en `html, body`; `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">`. Safari iOS ignora históricamente `user-scalable=no`, así que conviene además cancelar los eventos `gesturestart` y el doble toque con `preventDefault()` en listeners no pasivos. Esto es conocimiento general no verificado en esta sesión: hay que probarlo en dispositivo.
- Joystick "flotante": aparece donde el dedo toca en la mitad izquierda, con zona muerta (~10-15 % del radio) y radio máximo fijo; la mitad derecha rota la cámara con el delta de movimiento. Guardar el `pointerId` de cada función en `pointerdown` y atender `pointerup` y `pointercancel` para liberar.
- Botones separados (saltar, excavar/colocar) como elementos DOM encima del canvas con sus propios handlers, o toque corto sin arrastre en la zona derecha para la acción de destruir.
- Usar `getCoalescedEvents()` no es necesario para la cámara; basta acumular deltas y aplicarlos una vez por frame en `requestAnimationFrame`, evitando trabajo pesado dentro de los handlers.
- Pointer Lock no existe en móvil táctil; detectar el modo con `pointerType === "touch"` en lugar de por user agent para soportar también ratón y teclado.
- Respetar `env(safe-area-inset-*)` para que los controles no queden bajo la muesca o la barra de gestos, y solicitar pantalla completa en Android cuando sea posible (la Fullscreen API para elementos arbitrarios no está disponible en iPhone, según mi conocimiento, no verificado aquí).

### Gaps
- No encontré una fuente que confirme que `touch-action: none` por sí solo evita el pinch-zoom y el doble toque en iOS Safari actual (iOS 26).
- No hallé guías autoritativas (MDN, web.dev) leídas completas sobre joysticks virtuales; las fuentes son blogs y bugs de WebKit, vistos solo como fragmentos.
- No hay datos sobre latencia táctil ni sobre el efecto de `getCoalescedEvents` o `pointerrawupdate` en móviles.
