# Fourier Art Encoder — Showcase

**Engineered by [Kamil Slodki](https://www.linkedin.com/in/kamilslodki/)** · Valencia, España · Remote-first

**Pipeline reproducible de codificación matemática de imágenes en representaciones algorítmicas explícitas (Series de Fourier 2D sparsas con top-K coeficientes seleccionados por magnitud sobre los 3 canales RGB independientemente) que permite (a) reconstruir la imagen pixel-a-pixel desde la fórmula matemática con fidelidad medible vía PSNR/SSIM, (b) generar la fórmula completa en `.txt` humanamente legible (`I_c(x,y) = (1/HW) × Σ_k [ a_k·cos(2π(m_k·x/W + n_k·y/H)) - b_k·sin(2π(m_k·x/W + n_k·y/H)) ]` por canal RGB), (c) generar animaciones GIF/MP4 con 12 estilos visuales (epicycles · cyberpunk · vaporwave · particles · spectrum · terminal · combined · nebula · stipple · contours · equation · yeganeh) donde el código matemático se escribe progresivamente mientras la imagen emerge visualmente coeficiente a coeficiente, (d) reconstruir representaciones complementarias vía contours (Canny edges + Fourier) y SIREN (Implicit Neural Representation con redes neuronales de coordenadas), y (e) operación inversa OCR-to-animation que detecta ecuaciones LaTeX en imágenes y genera animaciones de su escritura. CLI completa con 5 comandos (`artcode-encode` · `artcode-render` · `artcode-ocr-animate` · `artcode-doctor` · `artcode-demo`) y diagnóstico de entorno, 4 ADRs versionadas (incluyendo migración reciente de `numpy.fft.fft2` a `numpy.fft.rfft2/irfft2` con radial ordering · ADR-004), suite de tests con 51+ pruebas pytest cubriendo paths de encoding · reconstrucción · métricas · estilos · OCR pipeline, determinismo garantizado por invariante (misma entrada produce mismo output bit-a-bit con semillas y orden fijos), arquitectura modular con responsabilidad única por módulo (fourier encoder · ifft decoder · metrics PSNR/SSIM · style engine composable con paletas + transitions + base classes · OCR opcional vía pytesseract + pix2tex). Stack Python 3 + NumPy + SciPy FFT + Pillow + OpenCV + scikit-image + matplotlib + imageio-ffmpeg + moviepy + typer + rich + pytest. Proyecto propio de investigación creative engineering · representación matemática verificable como arte.**

[![Type](https://img.shields.io/badge/type-showcase%20%C2%B7%20producto%20propio-blue.svg)](#sobre-este-showcase)
[![Track](https://img.shields.io/badge/track-A%20%C2%B7%20AI%20Creative%20Engineering-blue.svg)](#tracks-target)
[![Status](https://img.shields.io/badge/status-investigaci%C3%B3n%20activa-success.svg)](#estado-y-madurez-técnica)
[![Role](https://img.shields.io/badge/role-AI%20Systems%20Engineer%20%C2%B7%20Creative%20Engineering-blueviolet.svg)](#contacto)
[![Engineering Doctrine](https://img.shields.io/badge/engineering%20doctrine-5%20protocols-9cf.svg)](#sistema-operativo-de-ingeniería-del-autor)
[![Domain](https://img.shields.io/badge/domain-fourier%20encoding%20%C2%B7%20generative%20art%20%C2%B7%20PSNR%2FSSIM-9cf.svg)](#capacidades)
[![Stack](https://img.shields.io/badge/stack-Python%20%7C%20NumPy%20%7C%20SciPy%20%7C%20OpenCV%20%7C%20Pillow%20%7C%20Typer-informational.svg)](#stack-técnico)

<sub>Última actualización: 2026-05-19</sub>

> **Sobre el alcance del showcase**: las obras visualizadas a continuación están **en dominio público** (Mona Lisa, Leonardo da Vinci, c. 1503). El código fuente del proyecto privado no se publica — el showcase describe la **arquitectura, algoritmos y patrones técnicos**, junto con outputs visuales reales como evidencia de fidelidad. Imágenes con personas identificables, fotografías personales del autor, samples con contenido sensible o derivativos con copyright NO se publican.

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

## La obra como prueba — Mona Lisa

> Leonardo da Vinci, c. 1503 · Museo del Louvre · **dominio público**.

### Original y reconstrucción matemática

| Original | Reconstrucción desde fórmula matemática |
|---|---|
| ![Mona Lisa original](assets/screenshots/01-mona-lisa-original.png) | ![Mona Lisa reconstrucción](assets/screenshots/02-mona-lisa-reconstructed.png) |

La imagen de la derecha **NO es la original**. Es la imagen reconstruida desde una Serie de Fourier 2D con `K=5000` coeficientes por canal RGB seleccionados por magnitud. La fórmula completa que la produce está en [`assets/equations/mona-lisa-fourier-formula.txt`](assets/equations/mona-lisa-fourier-formula.txt) y mide ~349 líneas de matemática humanamente legible. PSNR / SSIM se calculan como verificación post-reconstrucción.

### Representaciones complementarias

| Contornos (Canny + Fourier) | SIREN (Implicit Neural Representation) |
|---|---|
| ![Contours](assets/screenshots/04-mona-lisa-contours.png) | ![SIREN](assets/screenshots/05-mona-lisa-siren-implicit.png) |

- **Contornos**: detección de bordes Canny seguida de codificación Fourier de la imagen binaria de contornos. Cuenta la **estructura geométrica** de la obra.
- **SIREN**: reconstrucción con red neuronal de coordenadas (Implicit Neural Representation con activaciones sinusoidales). Cuenta la imagen como **función continua aprendida**, no discreta muestreada.

### La fórmula que reconstruye la obra (snippet)

```
======================================================================
SERIE DE FOURIER 2D - RECONSTRUCCION MATEMATICA
======================================================================

Dimension: 266 x 400 pixeles
Coeficientes por canal: 5000

FORMULA GENERAL:
----------------------------------------------------------------------
I_c(x,y) = (1/HW) * Σ_k [ a_k·cos(2π(m_k·x/W + n_k·y/H))
                        - b_k·sin(2π(m_k·x/W + n_k·y/H)) ]
```

Donde `(x, y)` son coordenadas del pixel · `(W, H)` dimensiones de la imagen · `(m_k, n_k)` frecuencias espaciales (horizontal · vertical) · `a_k = Re(F[n_k, m_k])` coeficiente coseno · `b_k = Im(F[n_k, m_k])` coeficiente seno · `K` el número de coeficientes (determina fidelidad). Formula completa con los 5.000 coeficientes en [`assets/equations/mona-lisa-fourier-formula.txt`](assets/equations/mona-lisa-fourier-formula.txt).

---

## Estilos artísticos — el código emerge mientras la imagen aparece

12 estilos visuales composables. Cada estilo es una clase Python que hereda de `StyleBase` y compone paletas (`ColorPalette`) con motores de transición (`TransitionEngine`). Animaciones reproducibles bit-a-bit dados los mismos coeficientes Fourier de entrada.

### Cyberpunk · Vaporwave · Particles · Spectrum

| Cyberpunk | Vaporwave |
|---|---|
| ![Cyberpunk](assets/screenshots/06-style-cyberpunk.gif) | ![Vaporwave](assets/screenshots/07-style-vaporwave.gif) |

| Particles | Spectrum (mandala radial) |
|---|---|
| ![Particles](assets/screenshots/08-style-particles.gif) | ![Spectrum](assets/screenshots/09-style-spectrum.gif) |

### Epicycles · Terminal · Combined (multi-estilo)

| Epicycles (círculos Fourier giratorios) | Terminal (código emergente) |
|---|---|
| ![Epicycles](assets/screenshots/10-style-epicycles.gif) | ![Terminal](assets/screenshots/11-style-terminal.gif) |

| Combined — los 6 estilos compuestos en una sola animación |
|---|
| ![Combined](assets/screenshots/12-style-combined.gif) |

Otros estilos disponibles (no incluidos como GIF por tamaño): `nebula` (cosmología nebular) · `stipple` (puntillismo matemático) · `contours` (líneas de contorno con flujo) · `equation` (ecuación LaTeX renderizada como obra) · `yeganeh` (notación Unicode LaTeX en composición artística).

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
src/artcode/
├── fourier.py              # FFT encode/decode + radial ordering
├── metrics.py              # PSNR / SSIM
├── viz.py                  # Composición de frames
├── styles/                 # 12 estilos como clases composables
│   ├── base.py            # StyleBase (clase abstracta)
│   ├── palettes.py        # ColorPalette
│   ├── transitions.py     # TransitionEngine
│   ├── cyberpunk.py
│   ├── vaporwave.py
│   ├── particles.py
│   ├── spectrum.py
│   ├── epicycles.py
│   ├── terminal.py
│   ├── combined.py
│   ├── nebula.py
│   ├── stipple.py
│   ├── contours.py
│   ├── equation.py
│   └── yeganeh.py
├── ocr.py                  # pytesseract + pix2tex (opcional)
└── cli.py                  # typer + rich

scripts/
├── fourier_encode.py       # CLI wrapper
├── fourier_render.py       # CLI wrapper
├── demo.py                 # Pipeline E2E
└── doctor.py               # Diagnóstico

tests/                      # 51+ tests pytest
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
| **Tests** | pytest + pytest-cov | 51+ tests · paths críticos cubiertos |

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

- **Investigación activa** del autor con commits recientes (último rfft encoder con radial ordering · enero 2026).
- **51+ tests pytest** cubriendo paths críticos (encoding · reconstrucción · métricas · estilos · OCR pipeline).
- **5.800+ líneas de código** en librería core + scripts CLI.
- **4 ADRs versionadas** documentando decisiones estructurales con plantilla fija.
- **Documentación técnica** completa: `ARQUITECTURA.md` · `EXTRACCION_FOURIER.md` · `artistic_styles.md` · `ocr_animacion.md`.
- **CLI funcional** con 5 comandos + diagnóstico de entorno.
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
- LinkedIn: [Kamil Slodki](https://www.linkedin.com/in/kamilslodki/)
- Portfolio: [satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio)

Disponible para **founding / staff AI roles** (remote · full-time + equity · incluyendo startups de AI creativa · generative tooling · explainable AI) y **B2B consulting / fractional CTO engagements** (retainer · day-rate · proyectos cerrados). Para consultas técnicas concretas, briefings de proyecto o detalles de compensación, escribir directamente al email comercial.
