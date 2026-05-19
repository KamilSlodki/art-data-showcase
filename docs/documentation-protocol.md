# Protocolo de documentación

Este proyecto se desarrolló bajo el protocolo de documentación propio del autor, replicado cross-proyecto en múltiples proyectos del ecosistema. **La documentación es activo de primera clase, no afterthought.**

> Este showcase aplica sanitización por consideraciones de privacidad y derechos de autor. **Obras en dominio público** (Mona Lisa, Leonardo da Vinci, c. 1503) se usan como evidencia visual de fidelidad. Fotografías personales del autor con personas identificables, obras derivativas con copyright, samples internos del proyecto privado y código fuente del repositorio privado NO se publican.

---

## 5 capas documentales

### 1. arc42 — Marco de arquitectura del software

Marco estandarizado. En el proyecto privado se cubren las secciones técnicas (estrategia · vista de bloques · runtime · cross-cutting · calidad). En el showcase público se proyecta la arquitectura esencial vía Mermaid + descripción textual.

### 2. C4 — Modelo visual de arquitectura

Notación Simon Brown: Context · Container · Component · Code. En este showcase se publican los niveles **Context** y **Container** vía Mermaid (render nativo en GitHub).

### 3. ADR — Architecture Decision Records

4 ADRs versionadas con plantilla fija:

```
contexto: <problema o trade-off>
decisión: <qué se elige y por qué>
alternativas: <evaluadas y descartadas>
consecuencias: <impacto positivo + negativo + nuevas dependencias>
plan_rollout: <pasos para aplicar>
plan_rollback: <pasos para revertir>
```

Ejemplo público: **ADR-004 · Migración `fft2` → `rfft2/irfft2` con radial ordering**. Trade-off de espacio (mitad del espectro complejo simétrico) vs estabilidad visual de la animación al añadir coeficientes en orden de magnitud + distancia radial al centro del espectro.

### 4. Runbooks operativos

Procedimientos: encoding por lote · validación de fidelidad · regeneración de estilos · diagnóstico de entorno. El proyecto incluye `artcode-doctor` como runbook ejecutable (script que verifica ffmpeg · exiftool · ImageMagick · tesseract).

### 5. Postmortems formales

Cada bug fix o regresión visual cierra con postmortem: cronología · causa raíz (5 whys) · acción correctiva → ADR si corresponde · métrica de prevención. Los aprendizajes transferibles alimentan el engineering-playbook cross-proyecto.

---

## Documentación técnica publicada (en el proyecto privado)

- `ARQUITECTURA.md` — vista de bloques + flujo de datos + fórmula matemática.
- `EXTRACCION_FOURIER.md` — detalles del algoritmo de selección top-K + radial ordering.
- `artistic_styles.md` — catálogo de los 12 estilos visuales con parámetros.
- `ocr_animacion.md` — pipeline OCR-to-animation (tesseract + pix2tex).
- 4 ADRs en `adr/` con plantilla fija.

En el showcase público se referencia el contenido pero no se publica el detalle interno para preservar la separación entre research notebook privado y portfolio público.

---

## Disciplina cross-proyecto

- **Engineering-playbook propio** con disciplina doctrinal cross-proyecto.
- **`verify-findings` adversarial**: auditoría con segundo agente independiente. Ratio de ruido objetivo < 15 %.
- **Convenciones**: español · sin emojis decorativos · tono operativo y directo.
- **Determinismo invariante**: misma entrada produce mismo output bit-a-bit (semillas + orden fijos · verificable por hash).
- **Calidad medible**: PSNR + SSIM reportados en cada reconstrucción.
- **OPSEC explícita**: imágenes con personas identificables, fotografías personales y obras con copyright quedan fuera del scope público.

---

*Detalles operativos completos del proyecto privado bajo consideraciones de privacidad y derechos de autor.*
