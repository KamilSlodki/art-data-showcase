# Fourier Art Encoder — Showcase

**Engineered by [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)** · Valencia, España · Remote-first

**Pipeline reproducible de codificación matemática de imágenes en representaciones algorítmicas explícitas (Series de Fourier 2D sparsas con top-K coeficientes seleccionados por magnitud sobre los 3 canales RGB independientemente) que permite (a) reconstruir la imagen pixel-a-pixel desde la fórmula matemática con fidelidad medible vía PSNR/SSIM, (b) generar la fórmula completa en `.txt` humanamente legible (`I_c(x,y) = (1/HW) × Σ_k [ a_k·cos(2π(m_k·x/W + n_k·y/H)) - b_k·sin(2π(m_k·x/W + n_k·y/H)) ]` por canal RGB), (c) generar animaciones GIF/MP4 con 12 estilos visuales (epicycles · cyberpunk · vaporwave · particles · spectrum · terminal · combined · nebula · stipple · contours · equation · yeganeh) donde el código matemático se escribe progresivamente mientras la imagen emerge visualmente coeficiente a coeficiente, (d) reconstruir representaciones complementarias vía contours (Canny edges + Fourier) y SIREN (Implicit Neural Representation con redes neuronales de coordenadas), y (e) operación inversa OCR-to-animation que detecta ecuaciones LaTeX en imágenes y genera animaciones de su escritura. CLI completa con 5 comandos (`artcode-encode` · `artcode-render` · `artcode-ocr-animate` · `artcode-doctor` · `artcode-demo`) y diagnóstico de entorno, 4 ADRs versionadas (incluyendo migración reciente de `numpy.fft.fft2` a `numpy.fft.rfft2/irfft2` con radial ordering · ADR-004), suite de tests con 51+ pruebas pytest cubriendo paths de encoding · reconstrucción · métricas · estilos · OCR pipeline, determinismo garantizado por invariante (misma entrada produce mismo output bit-a-bit con semillas y orden fijos), arquitectura modular con responsabilidad única por módulo (fourier encoder · ifft decoder · metrics PSNR/SSIM · style engine composable con paletas + transitions + base classes · OCR opcional vía pytesseract + pix2tex). Stack Python 3 + NumPy + SciPy FFT + Pillow + OpenCV + scikit-image + matplotlib + imageio-ffmpeg + moviepy + typer + rich + pytest. Proyecto propio de investigación creative engineering · representación matemática verificable como arte.**

[![Type](https://img.shields.io/badge/type-showcase%20%C2%B7%20producto%20propio-blue.svg)](#sobre-este-showcase)
[![Track](https://img.shields.io/badge/track-A%20%C2%B7%20AI%20Creative%20Engineering-blue.svg)](#tracks-target)
[![Status](https://img.shields.io/badge/status-investigaci%C3%B3n%20activa-success.svg)](#estado-y-madurez-técnica)
[![Role](https://img.shields.io/badge/role-AI%20Systems%20Engineer%20%C2%B7%20Creative%20Engineering-blueviolet.svg)](#contacto)
[![Engineering Doctrine](https://img.shields.io/badge/engineering%20doctrine-5%20protocols-9cf.svg)](#sistema-operativo-de-ingeniería-del-autor)
[![Domain](https://img.shields.io/badge/domain-fourier%20encoding%20%C2%B7%20generative%20art%20%C2%B7%20PSNR%2FSSIM-9cf.svg)](#capacidades)
[![Stack](https://img.shields.io/badge/stack-Python%20%7C%20NumPy%20%7C%20SciPy%20%7C%20OpenCV%20%7C%20Pillow%20%7C%20Typer-informational.svg)](#stack-técnico)

<sub>Última actualización: 2026-12-23</sub>

> **Sobre el alcance del showcase**: la obra base de la prueba de reconstrucción es la Mona Lisa de Leonardo (c. 1503 · dominio público). Las composiciones de la sección de análisis matemático combinan **obras clásicas en dominio público** + **referencias generadas o re-interpretadas por IA** usadas como input al pipeline. Anotaciones, vectorizaciones, etiquetados FACS, espirales de φ, espacios latentes y composiciones gráficas son obra del autor. El código fuente del proyecto privado no se publica — el showcase describe la **arquitectura, algoritmos y patrones técnicos**, junto con outputs visuales reales como evidencia. Imágenes con personas identificables, fotografías personales del autor, samples con contenido sensible o derivativos con copyright NO se publican.

---

## Sobre este showcase

Proyecto propio de investigación en **AI creative engineering**: convertir cualquier imagen en una **representación matemática explícita y reproducible** (Serie de Fourier 2D) que permite:

1. **Reconstruir** la imagen pixel-a-pixel desde la fórmula matemática.
2. **Verificar** fidelidad cuantificable con PSNR y SSIM.
3. **Generar** la fórmula completa como texto matemático humanamente legible.
4. **Renderizar** animaciones donde el código matemático se escribe mientras la imagen emerge visualmente.
5. **Estilizar** la emergencia con 12 estilos artísticos composables.

La pieza no es FFT trivial — es la **fusión coherente** de tres dimensiones: rigor matemático, ingeniería reproducible y output artístico. Cada obra producida es a la vez algoritmo, ecuación y arte.

---

## Tracks target

Track A — **AI Creative Engineering**. Founding / staff AI engineer en startups creativas (Midjourney · Runway · Stability AI · Black Forest Labs · agencias creativas con LLM), AI artists tooling, generative art platforms. El proyecto demuestra rigor técnico (PSNR/SSIM verificable · determinismo invariante · tests automatizados · ADRs versionadas) aplicado a un dominio creativo donde habitualmente domina el código rápido y desechable.

---

## La obra como prueba — Mona Lisa reconstruida

> Leonardo da Vinci, c. 1503 · Museo del Louvre · **dominio público**.

### Reconstrucción matemática

![Mona Lisa reconstruida desde Series Fourier 2D](assets/screenshots/02-mona-lisa-reconstructed.png)

Esta **NO es la imagen original**. Es la Mona Lisa reconstruida desde una Serie de Fourier 2D con `K=5000` coeficientes por canal RGB seleccionados por magnitud. La fórmula completa que la produce está en [`assets/equations/mona-lisa-fourier-formula.txt`](assets/equations/mona-lisa-fourier-formula.txt) y mide ~349 líneas de matemática humanamente legible. PSNR / SSIM se reportan como verificación post-reconstrucción.

### La fórmula

```
Dimension: 266 x 400 pixeles
Coeficientes por canal: 5000

I_c(x,y) = (1/HW) * Σ_k [ a_k·cos(2π(m_k·x/W + n_k·y/H))
                        - b_k·sin(2π(m_k·x/W + n_k·y/H)) ]
```

Donde `(x, y)` son coordenadas del pixel · `(W, H)` dimensiones · `(m_k, n_k)` frecuencias espaciales · `a_k = Re(F[n_k, m_k])` coeficiente coseno · `b_k = Im(F[n_k, m_k])` coeficiente seno · `K` el número de coeficientes (determina fidelidad). Fórmula completa con los 5.000 coeficientes en [`assets/equations/mona-lisa-fourier-formula.txt`](assets/equations/mona-lisa-fourier-formula.txt).

### Estilos visuales — los 6 estilos compuestos en una sola animación

![Combined style](assets/screenshots/12-style-combined.gif)

12 estilos visuales composables (`epicycles` · `cyberpunk` · `vaporwave` · `particles` · `spectrum` · `terminal` · `combined` · `nebula` · `stipple` · `contours` · `equation` · `yeganeh`). Cada estilo es una clase Python que hereda de `StyleBase` y compone paletas (`ColorPalette`) con motores de transición (`TransitionEngine`). Animaciones reproducibles bit-a-bit dados los mismos coeficientes Fourier de entrada.

---

## Análisis matemático de composición artística

Más allá del encoder Fourier, el proyecto explora la **representación matemática como herramienta de análisis de obras**: vectores de mirada, espacios latentes, topologías, equipotenciales, FACS (Facial Action Coding System) y análisis composicional con golden ratio. Cada pieza es a la vez **diagrama matemático** y **lectura artística** sobre obras clásicas en dominio público.

### Vectores de mirada con golden ratio φ

![Gaze vectors with golden ratio](assets/screenshots/03-gaze-vectors-golden-ratio.png)

Reconstrucción matemática de la **dirección de mirada** sobre una obra: vectores que parten del punto focal, ángulos medidos, horizon line, vanishing point, espiral áurea φ como guía de composición.

### Espacio latente sobre cuadrícula deformada

![Latent space deformed grid](assets/screenshots/04-latent-space-deformed-grid.png)

Visualización del espacio latente proyectado sobre una **cuadrícula deformada** por la dirección dominante. Patrón típico de análisis PCA aplicado a sub-espacios de pixels.

### Topología y patrones recurrentes

| Topología grid + patrones | Curvas equipotenciales |
|---|---|
| ![Topology grid](assets/screenshots/05-topology-grid-patterns.png) | ![Equipotential](assets/screenshots/06-equipotential-curves-vector.png) |

| Superficie 3D + vector | Silueta + rayos divergentes |
|---|---|
| ![Topology 3D](assets/screenshots/07-topology-3d-vector.png) | ![Perception rays](assets/screenshots/10-perception-rays-silhouette.png) |

### Análisis aplicado a composiciones figurativas

| Vectores de mirada · anclaje a φ | FACS · microexpresiones |
|---|---|
| ![Gaze on figurative composition](assets/screenshots/08-gaze-vectors-classical-painting.png) | ![FACS microexpressions](assets/screenshots/09-facs-microexpressions-renaissance.png) |

- **Vectores de mirada**: identificación de los puntos focales de los personajes en una composición figurativa, vectorización de las direcciones de mirada, anclaje con golden ratio φ + horizon line + vanishing point.
- **FACS microexpressions**: detección y etiquetado de microexpresiones faciales (tristeza · miedo · ira · desprecio · compasión · …) usando taxonomía FACS estándar (Facial Action Coding System de Ekman/Friesen) con codificación de Action Units (AU1+4, AU1+2+4+5, AU4+5+7+23, …).

> Las composiciones figurativas usadas como base de análisis combinan **obras clásicas en dominio público** + **referencias generadas o re-interpretadas por IA**. Las anotaciones, vectorizaciones, etiquetados FACS y composiciones gráficas son obra del autor.

---

## Líneas clásicas de pensamiento y algoritmos modernos — una confrontación

La propuesta de esta sección es **confrontar líneas clásicas de pensamiento con algoritmos reales** para encontrar **similitudes deliberadas**, no metáforas decorativas. La tesis es directa: cada algoritmo moderno reproduce una vieja apuesta epistemológica. El empirismo de Locke y Hume dice que el conocimiento se construye a partir de la experiencia sensible repetida → el deep learning supervisado hace exactamente lo mismo con datos. El idealismo platónico dice que las cosas particulares son sombras de ideas continuas perfectas → SIREN aprende la imagen como función continua, no como pixels discretos. El racionalismo cartesiano dice que existe verdad matemática derivable por necesidad lógica → la transformada de Fourier es función matemática pura sin estadística.

La tabla no es ilustrativa. **Es trazabilidad**: cuando este proyecto elige Fourier en lugar de un modelo generativo, está eligiendo realismo + racionalismo sobre empirismo opaco. Cuando elige publicar la fórmula en `.txt` legible, está eligiendo el ideal cartesiano de razón transparente sobre la caja negra. Cuando deja convivir 12 estilos visuales, acepta el romanticismo. Cuando expone múltiples representaciones (Fourier · Contours · SIREN), acepta el postestructuralismo.

Las filas siguientes formalizan estas correspondencias por columnas: la tesis filosófica clásica · el algoritmo moderno que reproduce esa tesis · cómo se materializa en Art Data.

| Línea clásica de pensamiento | Tesis filosófica central | Correlato algorítmico moderno | Implementación en Art Data |
|---|---|---|---|
| **Realismo (s. XIX)** | La realidad existe independiente del observador y puede representarse fielmente · fidelidad como virtud central | Representación matemática **explícita y verificable** (no caja negra) · compresión con prueba de fidelidad | Series de Fourier 2D · reconstrucción pixel-a-pixel verificada por PSNR + SSIM · fórmula `.txt` humanamente legible |
| **Idealismo platónico** | Las cosas particulares son sombras imperfectas de **ideas perfectas** · la matemática es la forma de las ideas | Funciones continuas matemáticas como "idea pura" · pixels discretos como "sombra muestreada" | **SIREN** (Implicit Neural Representation con activaciones sinusoidales) · aprende la imagen como función continua ψ(x,y), no como pixels discretos |
| **Empirismo (Locke · Hume)** | Todo conocimiento proviene de la experiencia sensible · *tabula rasa* que aprende del dato | **Deep learning supervisado** · redes neuronales que aprenden patrones por exposición a datos | SIREN como modelo entrenado sobre la imagen original · aprende la función subyacente a partir de coordenadas muestreadas |
| **Racionalismo (Descartes · Spinoza · Leibniz)** | El conocimiento por razón pura · estructura matemática del mundo accesible a priori · necesidad lógica | Matemática como cimiento · algoritmo derivado por necesidad lógica (no por estadística) · invariantes verificables | **Determinismo invariante**: la transformación es función matemática pura, no estimación · misma entrada produce mismo output bit-a-bit · semillas + radial ordering fijos |
| **Clasicismo · armonía áurea (Vitruvio · Alberti)** | La belleza emerge de la proporción · φ como invariante estético universal · regla por encima de inspiración | Algoritmos de composición geométrica · análisis de proporciones · alineamiento con razones canónicas | Vectores de mirada anclados a **golden ratio φ** · análisis de `horizon line` + `vanishing point` en composiciones figurativas |
| **Estructuralismo (Saussure · Lévi-Strauss)** | Los sistemas culturales se entienden por sus **estructuras subyacentes** · taxonomías formales · oposiciones binarias | Taxonomías cerradas · ontologías formales · sistemas de coordenadas como red conceptual | **FACS Action Units** (taxonomía cerrada de microexpresiones faciales) · 12 estilos como conjunto cerrado de transformaciones |
| **Pragmatismo (Peirce · James · Dewey)** | La verdad es **lo que funciona** · primacía de la consecuencia práctica sobre la corrección abstracta | Métricas operacionales como contrato · A/B testing · KPIs como verdad operativa | Verificación post-reconstrucción con PSNR/SSIM como **invariante de fidelidad medible** · resultado importa, mecanismo no |
| **Constructivismo (Piaget)** | El conocimiento se construye activamente · el sujeto estructura la experiencia mediante esquemas reorganizables | Frameworks composables · clases base + herencia · transformaciones componibles a partir de primitivos | **StyleBase** + `ColorPalette` + `TransitionEngine` como primitivos componibles · cada estilo es una composición de bloques reorganizables |
| **Romanticismo** | Primacía de la **expresión subjetiva** · genio creativo · indeterminación como virtud · ruptura con la regla | Generative AI estocástica · GANs · diffusion models con seed aleatoria · gusto del modelo | Estilos `cyberpunk` · `vaporwave` · `nebula` como expresión interpretativa contra la pura reconstrucción exacta |
| **Postestructuralismo (Derrida · Foucault · Deleuze)** | **Multiplicidad de lecturas** · descentralización del significado · deconstrucción · rizoma vs raíz | Modelos multi-decoder · ensembles · representaciones complementarias · sin única "verdad" del input | Múltiples representaciones del mismo input: Fourier · Contours (Canny+Fourier) · SIREN · cada una "lee" la imagen distinto |
| **Materialismo dialéctico (Hegel · Marx)** | La realidad es **proceso** · contradicción como motor del cambio · síntesis emergente del conflicto | Optimización iterativa · gradient descent · backpropagation · iteración como mecanismo de progreso | Reconstrucción **progresiva**: cada frame añade `step` coeficientes nuevos · la imagen emerge dialécticamente de la suma parcial |
| **Hermenéutica (Gadamer · Ricoeur)** | Toda interpretación se hace desde un **horizonte** previo · circularidad del comprender · fusion of horizons | Modelos con prior · fine-tuning · transfer learning · conocimiento previo como punto de partida | Todo etiquetado FACS se hace desde un marco teórico previo (la taxonomía Ekman/Friesen no es neutra: condiciona qué cuenta como microexpresión legible) · la herramienta lleva incorporado su horizonte |

Cada fila no es metáfora sino **trazabilidad real**: el código se diseñó eligiendo conscientemente entre estas posturas. La sección no es decorativa — es la justificación filosófica de por qué este proyecto **no usa LLM como decisor** (rechaza el empirismo opaco), **garantiza determinismo** (acepta el racionalismo), **publica la fórmula** (acepta el realismo) y **deja convivir 12 estilos** (acepta el romanticismo). El sistema es **ecléctico por diseño** — toma de cada tradición lo que mejor resuelve cada subproblema.

> *Líneas exploradas en proyectos hermanos del autor pero no instanciadas en Art Data: **fenomenología** (Husserl · Merleau-Ponty) como base de multimodal grounding y embodied AI con sensores físicos como ancla semántica.*

---

## Capacidades

### Pipeline core

| Capacidad | Detalle |
|---|---|
| **Encoding FFT sparso** | Imagen RGB → top-K coeficientes FFT 2D por magnitud (K configurable: 2.000–50.000 típico) |
| **Reconstrucción determinista** | `numpy.fft.irfft2` con radial ordering (ADR-004) recupera la imagen pixel-a-pixel |
| **Métricas de calidad** | PSNR + SSIM calculados post-reconstrucción contra original para validar fidelidad |
| **Determinismo invariante** | Misma entrada produce mismo output bit-a-bit. Semillas + orden de coeficientes fijos. Verificable por hash |
| **Generación de fórmula** | Output `.txt` matemático humanamente legible con los K coeficientes y la ecuación general |
| **Reconstrucción complementaria** | Contours (Canny edges + Fourier) + SIREN (Implicit Neural Representation) |

### Animaciones

| Capacidad | Detalle |
|---|---|
| **12 estilos visuales** | Composables vía `StyleBase` + `ColorPalette` + `TransitionEngine` |
| **Reconstrucción progresiva** | Cada frame añade `step` coeficientes nuevos · la imagen emerge coeficiente a coeficiente |
| **Output GIF/MP4** | imageio-ffmpeg + moviepy (opcional para H.264) |
| **K-anim independiente** | El número de coeficientes para animación es independiente del K de encoding final |

### OCR-to-animation (extras opcionales)

| Capacidad | Detalle |
|---|---|
| **Detección de ecuaciones LaTeX** | pytesseract + pix2tex sobre imágenes que contienen fórmulas matemáticas |
| **Renderizado animado** | Convierte la ecuación detectada en animación de su escritura |
| **Pipeline inverso** | Imagen con ecuación → ecuación parseada → animación del texto matemático |

### CLI

| Comando | Función |
|---|---|
| `artcode-encode` | Imagen → coeficientes Fourier (`.npz` + `.txt` fórmula) |
| `artcode-render` | `.npz` → animación (GIF/MP4) en cualquier estilo |
| `artcode-ocr-animate` | Imagen con ecuación → LaTeX detectado → animación |
| `artcode-doctor` | Diagnóstico de entorno (ffmpeg · exiftool · ImageMagick · tesseract) |
| `artcode-demo` | Pipeline E2E con métricas reportadas |

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│  Imagen real (JPG · PNG · HEIC)                          │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│  ENCODER                                                 │
│  - Resize LANCZOS                                        │
│  - Normalize [0, 1] por canal                            │
│  - rfft2 por canal RGB                                   │
│  - Selección top-K coeficientes por magnitud             │
│  - Radial ordering (ADR-004)                             │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│  REPRESENTACIÓN ALGORÍTMICA                              │
│                                                          │
│  Formato .npz (binario):                                 │
│  - Coordenadas (m, n) de frecuencias                     │
│  - Valores complejos a + bi                              │
│                                                          │
│  Formato .txt (matemático humanamente legible):          │
│  I_c(x,y) = (1/HW) × Σ_k [ a_k·cos(2π(m_k·x/W +          │
│                                       n_k·y/H))          │
│                          - b_k·sin(...) ]                │
└──────────┬──────────────────────────────────┬───────────┘
           │                                  │
           ▼                                  ▼
┌──────────────────────────┐    ┌────────────────────────────┐
│  RECONSTRUCCIÓN          │    │  ANIMACIÓN                  │
│  irfft2 (radial)         │    │  12 estilos composables     │
│  PNG idéntico al original│    │  GIF/MP4 emergencia visual  │
│  PSNR + SSIM validados   │    │  Reproducible bit-a-bit     │
└──────────────────────────┘    └────────────────────────────┘
```

### Estructura de servicios

```
src/artcode/                # reorganizado en subpaquetes (diciembre 2026)
├── fourier/                # codificación y reconstrucción
│   ├── encoder.py         # FFT encode/decode + radial ordering
│   ├── transform.py
│   ├── viz.py             # Composición de frames
│   ├── latex_code.py      # Fórmula explícita
│   └── styles/            # Estilos como clases composables
│       ├── base.py        # StyleBase (clase abstracta) + ColorPalette
│       ├── composer.py    # Composición y post-proceso
│       ├── transition_engine.py
│       └── ...            # cyberpunk · vaporwave · particles · spectrum · epicycles · combined · nebula · stipple · contours · equation · organic · premium
├── lectura/                # OCR + animación de escritura (pytesseract + pix2tex, opcional)
├── revelados/              # Revelados artísticos (halftone · low-poly · stipple · matrix · laplaciano)
├── vision/                 # Detección y seguimiento sobre vídeo
├── montaje/                # Ingesta, timeline, motor de render y post-proceso de vídeo
├── instrumentos/           # Instrumentos de medida con contrato común: calculan, no dibujan
├── experimentos/           # Variantes en prueba, separadas del código estable
├── metrics.py              # PSNR / SSIM
└── io_utils.py

scripts/
├── fourier_encode.py       # CLI wrapper
├── fourier_render.py       # CLI wrapper
├── demo.py                 # Pipeline E2E
└── doctor.py               # Diagnóstico

tests/                      # 470+ tests pytest
docs/
├── ARQUITECTURA.md
├── EXTRACCION_FOURIER.md
├── artistic_styles.md
└── ocr_animacion.md
adr/                        # 4 ADRs versionadas
```

---

## Stack técnico

| Capa | Tecnología | Rol |
|---|---|---|
| **Core** | Python 3 | Lenguaje base |
| **FFT** | NumPy `rfft2 / irfft2` (radial ordering, ADR-004) | Encoding + reconstrucción determinista |
| **Image I/O** | Pillow + OpenCV + scikit-image | Lectura · resize LANCZOS · color spaces |
| **Math** | NumPy + SciPy | Operaciones sobre matrices complejas |
| **Métricas** | scikit-image (PSNR · SSIM) | Validación de fidelidad post-reconstrucción |
| **Visualización** | matplotlib + Pillow draw | Composición de frames |
| **Video** | imageio-ffmpeg + moviepy | MP4 con H.264 (extra opcional) |
| **OCR** | pytesseract + pix2tex + PyTorch | Detección de ecuaciones LaTeX (extra opcional) |
| **CLI** | typer + rich | Comandos + UX terminal colorizado |
| **Tests** | pytest + pytest-cov | 470+ tests · paths críticos cubiertos |

---

## Patterns técnicos diferenciadores

### 1. Representación matemática EXPLÍCITA (no caja negra)

Generative AI típica (Stable Diffusion, Midjourney) produce imágenes con pesos opacos en redes neuronales — **no se puede escribir la fórmula que generó la imagen**. Aquí la representación es **una serie de Fourier escrita en texto plano**. Cualquiera puede:
- Leer la fórmula.
- Verificar el cálculo a mano (para K pequeño).
- Reconstruir la imagen con cualquier lenguaje que sepa hacer FFT.
- Modificar coeficientes individuales y ver el efecto.

Es el patrón opuesto a black-box AI: **explicabilidad como invariante**.

### 2. Reconstrucción determinista verificable

Misma entrada → mismo output bit-a-bit. Verificable por hash del `.npz` y del `.png` reconstruido. Semillas fijas + orden de coeficientes radial (ADR-004) garantizan reproducibilidad cross-platform.

Esto importa en arte generativo porque permite **firmar y verificar autoría** de una obra computacional sin depender de blockchain o NFTs.

### 3. PSNR + SSIM como contrato de calidad

Cada reconstrucción reporta:
- **PSNR** (Peak Signal-to-Noise Ratio) — fidelidad pixel-a-pixel.
- **SSIM** (Structural Similarity Index) — fidelidad estructural percibida.

Esto convierte una obra subjetivamente "parecida" en métricamente medible. Patrón aplicable a cualquier sistema de compresión / transformación que tenga input y output reconstruido.

### 4. Estilos como clases composables (no hard-coded)

Cada estilo hereda de `StyleBase` y compone:
- Una `ColorPalette` (paleta dinámica por estilo).
- Un `TransitionEngine` (cómo aparecen los coeficientes).
- Un `FrameComposer` (cómo se mezclan código + imagen emergente).

Patrón aplicable a cualquier sistema generativo donde se quiera diversidad sin duplicación de código.

### 5. Migration safety con ADR-004 (rfft vs fft)

Migración de `numpy.fft.fft2` (complejo simétrico) a `numpy.fft.rfft2` (real input, mitad del espacio) con **radial ordering** para mantener la calidad visual de la animación al añadir coeficientes en orden de magnitud + distancia al centro del espectro.

ADR-004 documenta el trade-off, el plan de rollout y el plan de rollback. Patrón estándar de change-management aplicado a un cambio numérico crítico.

---

## Estado y madurez técnica

- **Investigación activa** del autor. Último hito (diciembre 2026): reorganización de la librería en siete subpaquetes con responsabilidad única (solo se movieron ficheros; la suite dio el mismo resultado antes y después) e incorporación de instrumentos de medida.
- **Instrumentos con contrato de datos**: cada instrumento calcula y devuelve una lectura con contrato común (fenómeno, procedencia del dato —medido, derivado, inferido o simulado—, unidades, espacio de coordenadas e incertidumbre declarada). La interpretación gráfica vive fuera del instrumento.
- **470+ tests pytest** cubriendo paths críticos (encoding · reconstrucción · métricas · estilos · revelados · montaje de vídeo · instrumentos).
- **17 000+ líneas de código** en la librería core, más los scripts CLI.
- **4 ADRs versionadas** documentando decisiones estructurales con plantilla fija.
- **Documentación técnica** completa: `ARQUITECTURA.md` · `EXTRACCION_FOURIER.md` · `artistic_styles.md` · `ocr_animacion.md`.
- **CLI funcional** con 6 puntos de entrada, incluido el diagnóstico de entorno.
- **Outputs verificables**: corpus de obras reconstruidas con métricas reportadas (Mona Lisa · obras clásicas en dominio público).

---

## Donde se aplica este patrón

El patrón "**representación matemática explícita + reconstrucción determinista verificable + métricas de fidelidad como invariante + estilos composables**" es horizontal a varios dominios:

- **Generative AI explicable**: alternativa a black-box GANs/diffusion cuando se necesita auditabilidad.
- **Compresión con verificación**: cualquier sistema lossy que necesite garantizar fidelidad mínima.
- **NFT / arte digital autenticable**: firma criptográfica sobre la fórmula matemática + métricas, no sobre la imagen.
- **Educación STEM**: visualizar conceptos abstractos (FFT, espacio de frecuencias, reconstrucción progresiva) en obras de arte reales.
- **Style transfer reproducible**: alternativa a neural style transfer cuando el output debe ser bit-a-bit reproducible.
- **Documentación científica reproducible**: figuras de papers como representaciones algorítmicas verificables.
- **Tooling para artistas generativos**: pipeline determinista cuando se quiere descartar la lotería de los modelos estocásticos.

---

## Sistema operativo de ingeniería del autor

Este proyecto se desarrolló bajo el sistema operativo de ingeniería propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema:

- **Automation Engineering Protocol** — stage-gate horizontal de cambio: change-spec → guard layer → release train → rollback playbook (visible en ADR-004 sobre migración rfft2).
- **Prompt Engineering Protocol** — diseño modular con catálogo cerrado de patrones (no aplicable aquí · sistema determinista sin LLM como decisor).
- **Post-Development Verification Protocol** — 4 niveles (estática · integración · canarios E2E con datos sintéticos · observabilidad).
- **Post-Development Gates** — gates pre-merge / pre-deploy / post-deploy con checklist bloqueante.
- **Frozen Zones & Regression Prevention** — CONFIG vs HEALTH · auditoría holística periódica.

Cada decisión estructural se documenta como ADR versionada. Cada cambio significativo pasa por verificación adversarial. Disciplina doctrinal cross-proyecto. La documentación es activo de primera clase.

Protocolo de documentación detallado (arc42 + ADR + runbooks + postmortems) en [`docs/documentation-protocol.md`](docs/documentation-protocol.md).

*Detalles operativos del proyecto privado (código fuente · samples de imágenes con personas identificables · obras con copyright · pipelines internos de research) NO se publican por consideraciones de privacidad y derechos de autor.*

---

## Contacto

**Kamil Slodki** — Valencia, España

- Email: `solutions.satdata@gmail.com`
- LinkedIn: [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)
- Portfolio: [satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio)

Disponible para **founding / staff AI roles** (remote · full-time + equity · incluyendo startups de AI creativa · generative tooling · explainable AI) y **B2B consulting / fractional CTO engagements** (retainer · day-rate · proyectos cerrados). Para consultas técnicas concretas, briefings de proyecto o detalles de compensación, escribir directamente al email comercial.
