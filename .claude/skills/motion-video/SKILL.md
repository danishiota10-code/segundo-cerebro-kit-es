---
name: motion-video
description: Crea videos animados en código (verticales para WhatsApp y Reels, con voz, subtítulos y música). Úsala cuando el usuario pida un motion, un video animado, un video de venta o un explicativo.
---

# Motion Video

Esta skill es la puerta de entrada. El proceso completo y la plantilla están en un repositorio aparte, porque pesan más de 1 GB una vez instalados.

1. Si existe `~/.claude/skills/motion-video/SKILL.md`, léelo completo y sigue ese proceso.
2. Si no existe, explica que la primera vez hay que instalarlo: solo funciona en Mac, necesita Homebrew y Google Chrome, baja cerca de 1 GB y tarda varios minutos. Espera el sí.
3. Con el sí, clona `https://github.com/danishiota10-code/motion-video-kit.git` en una carpeta temporal fuera del vault, lee su `README.md` y sigue el bloque de instrucciones para la IA.

El proceso está escrito en portugués. Conduce la conversación, el guion y los textos en el idioma del usuario. Para voz en español, en `scripts/gerar_google.py` de la copia del video cambia `pt-BR` por `es-US` en `languageCode` y en `name`, y deja que el usuario escuche las muestras antes de escoger.
