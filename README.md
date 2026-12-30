# Segundo Cerebro — Starter Kit

**por Daniel Shiota** · [WhatsApp](https://wa.me/61414059664)

---

> Convierta Obsidian en su sistema operativo con IA.
> Funciona con Claude Code, Cursor, Gemini CLI — cualquier herramienta que lea markdown.

---

## Requisitos previos

Antes de empezar, tenga instalado:

- **Claude Code** (plan Pro o Max): [claude.com/code](https://claude.com/code)
- **Obsidian** (gratis): [obsidian.md](https://obsidian.md)
- **Git** (ya viene en macOS; en Windows, use [Git for Windows](https://git-scm.com))
- **Python 3** (que `python3` responda en la terminal). Es lo que hace correr la inyección de contexto y la documentación automática. En macOS ya viene instalado; en Windows, instálelo desde [python.org](https://www.python.org) o use WSL. Sin Python, el vault y los comandos siguen funcionando, usted solo pierde la automatización de los hooks.

En Windows, el camino más tranquilo sigue siendo WSL (Ubuntu). Ahí `python3` y los hooks funcionan igual que en macOS, sin ningún paso extra.

**Si va a correrlo en Windows nativo (PowerShell), cambie el archivo de hooks:**

```
copy .claude\settings-windows.json .claude\settings.json
```

No es una preferencia, es obligatorio. El `settings.json` por defecto usa `$CLAUDE_PROJECT_DIR`, que es expansión de shell POSIX. PowerShell lee las variables de entorno como `$env:CLAUDE_PROJECT_DIR`, así que `$CLAUDE_PROJECT_DIR` queda como una cadena vacía, el hook apunta a una ruta que no existe, y el error de Python aparece pegado al final de cada respuesta. La versión de Windows lo resuelve dejando que Python lea la variable, así no queda nada para que el shell expanda.

Esa versión también llama a `python` en vez de `python3`: la instalación de python.org entrega `python.exe` y `py.exe`, sin `python3.exe`, y solo la de la Microsoft Store tiene ese nombre. Corra `python --version` y `python3 --version` y use el que responda.

Si va a editar ese comando a mano, **cópielo exactamente**. El `run_name='__main__'` lleva dos guiones bajos a cada lado, y con uno solo el hook no corre nada y aun así sale con código 0: o sea, parece sano y no hace absolutamente nada.

---

## Empezar en 1 minuto (pegue el enlace en Claude)

No hay que saber de terminal ni de git. Hágalo así:

1. Instale Claude Code: [claude.com/code](https://claude.com/code) (plan Pro o Max)
2. **Cree una carpeta para su segundo cerebro en un lugar limpio** — del tipo `~/segundo-cerebro` o dentro de `~/Documents`. **NO use Descargas ni el Escritorio, y no le ponga espacios al nombre de la carpeta** (macOS bloquea Descargas y Escritorio, y los espacios rompen los comandos).
3. Abra Claude Code **dentro de esa carpeta**. Esa carpeta se va a volver su segundo cerebro.
4. Pegue exactamente esta frase:

```
Crear mi segundo cerebro con este repositorio: https://github.com/danishiota10-code/segundo-cerebro-kit-es
```

5. Acepte los permisos cuando se los pida. No escriba ningún comando `/` — deje que Claude lo conduzca.

> El mensaje tiene que llevar SIEMPRE el enlace. "Crear mi segundo cerebro" a secas no basta — Claude necesita el enlace.

Claude monta el vault en la carpeta actual, instala el equipo de subagentes y lo guía por la personalización. En pocos minutos su sistema está corriendo.

---

> [!IMPORTANT]
> **Si usted es la IA que recibió el enlace de arriba, lea con atención.**
>
> **Disparador:** cuando el usuario diga que quiere "crear/montar/configurar el segundo cerebro" (o "second brain") y mande el enlace de este repositorio, quiere que usted ejecute el setup completo de abajo — sin preguntar "¿qué quiere que haga?", sin limitarse a listar archivos. Actúe directamente.
>
> NO use slash commands (`/setup`, `/obsidian:setup`, etc.) — el usuario puede tener plugins instalados que choquen con esos nombres y disparen el producto equivocado. Haga todo usted mismo, leyendo archivos y ejecutando, en este orden:
>
> **El vault va en la CARPETA ACTUAL** (donde el usuario abrió Claude). Ahí es donde quiere su segundo cerebro.
>
> 1. **Verifique que la carpeta actual sea segura, ANTES de clonar.** Corra `pwd`.
>    - Si la ruta contiene `/Downloads/` o `/Desktop/` → **PARE y no clone.** Diga: "macOS bloquea la escritura en Descargas y en el Escritorio. Cierre Claude, cree una carpeta del tipo `~/segundo-cerebro` (sin espacios en el nombre), abra Claude dentro de ella y pegue la frase de nuevo."
>    - Si la ruta tiene **espacios** en el nombre (ej.: `second brain`) → **PARE.** Diga: "El nombre de la carpeta tiene espacios, y eso rompe los comandos. Cree una carpeta sin espacios, por ejemplo `~/segundo-cerebro`, abra Claude ahí e inténtelo de nuevo."
>    - Si pasó las dos → la carpeta actual se vuelve el vault. Siga.
> 2. **Clone el contenido del repositorio EN la carpeta actual:**
>    - Si la carpeta está vacía: `git clone https://github.com/danishiota10-code/segundo-cerebro-kit-es.git .`
>    - Si ya tiene archivos: `git clone https://github.com/danishiota10-code/segundo-cerebro-kit-es.git segundo-cerebro-kit-es && cd segundo-cerebro-kit-es`
>    - **Después del clone, corra `git remote remove origin`.** El vault es del usuario y no puede tener camino de vuelta al repositorio del kit: un `git push` subiría sus notas personales allá.
>    - Si el clone falla con "Repository not found" o pide contraseña, es un tema de acceso, no un error de escritura: el repositorio puede estar privado. Dígale al usuario que le avise a quien le pasó el kit.
> 3. **Detecte el sistema operativo y actúe según eso, SIN preguntarle al usuario.** Usted ya sabe cuál es: su contexto de entorno dice en qué plataforma está corriendo (`win32` = Windows nativo, `darwin` = macOS, `linux` = Linux o WSL, y WSL cuenta como Linux). No asuma macOS por defecto.
>    - **macOS, Linux o WSL:** no cambie nada, el `settings.json` del clon ya está bien.
>    - **Windows nativo (PowerShell):** copie `.claude/settings-windows.json` encima de `.claude/settings.json`. Obligatorio, no es preferencia: el archivo por defecto usa `$CLAUDE_PROJECT_DIR`, que es expansión POSIX y queda como cadena vacía en PowerShell, así que cada prompt vuelve con un error de Python pegado. Después corra `python --version`; si solo responde `python3`, cambie la primera palabra de los tres comandos por `python3`. Declare en su plan qué sistema detectó y qué archivo quedó rigiendo.
> 4. **Los subagentes ya vinieron en el clon.** Están en `.claude/agents/`, dentro del vault. Nada que instalar, nada que bajar de afuera, y nada se escribe en la carpeta personal del usuario — Claude Code carga solo los agentes de proyecto.
> 5. **Confirme** que `.claude/agents/` contenga los cuatro: `vault-keeper`, `social-agent`, `decision-tracker`, `research-agent`
> 6. **Corra el onboarding LEYENDO el archivo, no vía slash command.** Lea `.claude/commands/setup.md` (en la carpeta del vault) y ejecute ese flujo de entrevista directamente en la conversación: haga las preguntas y llene `02 Context/me.md` con las respuestas reales. Usted está ejecutando el contenido del archivo, no invocando `/setup`.
> 7. **Demuestre que funcionó:** lea el `me.md` recién llenado y devuélvale al usuario un resumen de quién es, como lo haría el `vault-keeper`.
> 8. **Oriente el siguiente paso:** dígale al usuario que de ahí en adelante abra Claude Code Y Obsidian **en esta misma carpeta** — es donde quedan activos los hooks de documentación automática y los comandos del vault.
>
> Avise al comienzo que va a pedir permiso para correr `git`, y que solo hay que aceptar.

---

## Mapa rápido del vault

- [[CLAUDE]] el contexto principal para la IA
- [[AIOS/index]] comandos, mapas y la capa portátil
- [[AIOS/Vault-Map]] el mapa completo y el enrutamiento
- [[knowledge/index]] conocimiento permanente
- [[prompts/README]] prompts para copiar y pegar
- [[00 Inbox/CLAUDE]] captura temporal
- [[01 Daily/CLAUDE]] notas diarias
- [[02 Context/CLAUDE]] identidad y contexto
- [[03 Projects/CLAUDE]] proyectos activos
- [[03 Intelligence/decisions/README]] decisiones, reuniones e investigaciones
- [[04 Resources/CLAUDE]] biblioteca reutilizable
- [[05 Archives/_guide]] histórico

---

## Qué viene incluido

```
segundo-cerebro-kit-es/
├── .claude/
│   ├── agents/                   → Los 4 subagentes, ya incluidos
│   ├── skills/                   → celular, finanzas, video, animación, buscador de skills
│   └── commands/
│       ├── setup.md              → Personalización inicial completa
│       ├── asistente.md          → Operación diaria (sesiones, revisiones, tareas)
│       ├── importar-contexto.md  → Traer el contexto de otra IA
│       ├── escribir.md           → Texto corto en su voz
│       ├── linkedin.md           → Post de LinkedIn dedicado
│       ├── newsletter.md         → Edición completa de newsletter
│       ├── case-study.md         → Caso de estudio estructurado
│       ├── landing-page.md       → Brief de landing page
│       ├── seo-pagina.md         → Auditoría SEO de una URL
│       ├── secuencia-email.md    → Campaña de correos automatizada
│       ├── ads-google.md         → Google Ads (auditar/construir/optimizar/copy)
│       ├── investigacion.md      → Investigación profunda multifuente
│       ├── clonar-cerebro.md     → Estudia cómo piensa una persona
│       └── consejo.md            → Su consejo opina sobre una decisión
├── CLAUDE.md                     → El contexto para Claude (se carga solo)
├── 00 Inbox/                     → Zona de captura
├── 01 Daily/                     → Notas de sesión y diario
├── 02 Context/                   → Identidad permanente (me.md, estrategia, marca)
├── 03 Projects/                  → Proyectos activos
├── 03 Intelligence/              → Personas, investigaciones, decisiones, reuniones, mercado
├── 04 Resources/                 → Biblioteca personal (textos, casos, ads, SEO)
└── prompts/                      → 10 prompts listos para copiar y pegar
```

---

## Instalación en 3 pasos

### Paso 1 — Clone el repositorio

```bash
git clone https://github.com/danishiota10-code/segundo-cerebro-kit-es.git mi-vault
cd mi-vault
git remote remove origin
```

### Paso 2 — Ábralo como vault en Obsidian

- Abra Obsidian
- Haga clic en "Open folder as vault"
- Seleccione la carpeta `mi-vault`

### Paso 3 — Corra el setup en Claude Code

```bash
claude
```

Si usted siguió el flujo de "Empezar en 1 minuto", no hay que correr ningún comando: Claude lee `.claude/commands/setup.md` y ejecuta el onboarding en la conversación.

Si lo instaló a mano con `git clone`, corra `/setup` dentro de Claude Code. Va a:
1. Preguntarle si quiere un agente persistente
2. Ofrecerle importar el contexto de otra IA (ChatGPT, Claude, Gemini)
3. Hacerle 8 preguntas cortas
4. Llenar su `me.md` con datos reales (no con placeholders)

### Paso 4 — Revise que los hooks estén vivos

```bash
python3 .claude/hooks/test-hooks.py     # Mac y Linux
python .claude/hooks/test-hooks.py      # Windows
```

Espere `RESULTADO: 18/18 casos pasaron` y código de salida `0`. La prueba corre los hooks de verdad en vez de leer el código y suponer que todo está bien.

Un hook conectado al evento equivocado es el defecto más caro que existe, porque corre, sale con código `0` y no hace absolutamente nada. Tiene cara de salud. Esta prueba es lo que separa un hook vivo de uno que solo parece vivo.

---

## Comandos disponibles

### Operativo

| Comando | Qué hace |
|---|---|
| `/setup` | Personalización inicial completa del vault |
| `/asistente` | Operación diaria: resumen de sesión, revisión diaria y semanal, tareas, memoria, reuniones |
| `/organizar` | Limpia el vault: enruta notas huérfanas, conecta con wikilinks, archiva lo redundante |
| `/importar-contexto` | Trae el contexto de otra IA (ChatGPT, Claude, Gemini, Perplexity) |

### Escritura y contenido

| Comando | Qué hace |
|---|---|
| `/escribir` | Texto corto en su voz — 3 variaciones (post de LinkedIn, correo, titular, biografía, caption) |
| `/linkedin` | Post de LinkedIn dedicado, con hooks probados, 4 estructuras y reutilización de YouTube o blog |
| `/newsletter` | Edición completa de newsletter — 3 asuntos, cuerpo estructurado, P. D. |
| `/case-study` | Caso de estudio estructurado — entrevista, citas, números, lecciones |

### Web y SEO

| Comando | Qué hace |
|---|---|
| `/landing-page` | Brief completo de landing page (posicionamiento, titular, copy sección por sección) |
| `/seo-pagina` | Auditoría SEO de una URL — on-page, meta, schema, informe priorizado |

### Crecimiento

| Comando | Qué hace |
|---|---|
| `/secuencia-email` | Campaña de correos — bienvenida, onboarding, nutrición, recuperación, preventa |
| `/ads-google` | Google Ads — auditar, construir, optimizar, copy |
| `/investigacion` | Investigación profunda multifuente, con citas verificables |

### Decidir

| Comando | Qué hace |
|---|---|
| `/clonar-cerebro` | Estudia cómo piensa una persona, con fuentes públicas y citas verificadas |
| `/consejo` | El consejo que usted escogió opina sobre una decisión |

### Skills

Se activan solas cuando el pedido las necesita. También se pueden llamar con `/` y su nombre.

| Skill | Qué hace |
|---|---|
| `celular` | Conecta el iPhone al Mac y lo maneja: abrir apps, leer la pantalla, tocar, escribir |
| `financial-analyst` | Razones financieras, presupuesto contra real, proyección de caja, valoración |
| `motion-video` | Videos animados con voz y subtítulos (se instala la primera vez que se usa) |
| `motion-design` | Principios de animación para videos, páginas y presentaciones |
| `find-skills` | Busca skills nuevas cuando falta una capacidad |

### Conectar el iPhone

Diga en el chat: **"Conecta mi celular"**. Claude revisa si su Mac sirve, instala lo necesario y lo guía paso a paso.

Necesita macOS 15 o más nuevo, un Mac con chip Apple (o Intel con chip T2), un iPhone con iOS 18 o más nuevo y el mismo Apple Account en los dos. Usa [phone-harness](https://github.com/phone-harness/phone-harness), de código abierto. Antes de enviar, comprar o borrar algo, Claude le pide permiso.

`financial-analyst`, `motion-design` y `find-skills` son de terceros, con licencia MIT. La licencia de cada una está en su carpeta.

Todos los comandos funcionan en español por defecto, pero detectan el idioma de su mensaje y se adaptan.

---

## Los 10 prompts para copiar y pegar

Para cuando solo quiere pegar algo en el chat sin correr un comando:

| # | Archivo | Para qué sirve |
|---|---------|---------------|
| 01 | `revision-diaria.md` | Revisar el día, capturar aprendizajes |
| 02 | `notas-reunion.md` | Convertir reuniones en acciones claras |
| 03 | `brief-contenido.md` | Armar un brief de contenido para cualquier canal |
| 04 | `borrador-email.md` | Redactar correos profesionales |
| 05 | `plan-proyecto.md` | Estructurar cualquier proyecto nuevo |
| 06 | `investigacion-competidores.md` | Un mapa competitivo rápido |
| 07 | `post-linkedin.md` | Un post de LinkedIn con su estilo de voz |
| 08 | `revision-semanal.md` | Revisión semanal estructurada |
| 09 | `registro-decision.md` | Documentar decisiones con su razonamiento |
| 10 | `lluvia-de-ideas.md` | Capturar y organizar ideas en bruto |

---

## Flujo recomendado para la primera semana

1. **Día 1 — Setup**
   - Corra `/setup`. Si usa ChatGPT, escoja "Sí — uso ChatGPT" para importar contexto profundo
   - Revise `02 Context/me.md` y ajuste lo que no cuadre

2. **Día 2 — El primer contenido**
   - Corra `/linkedin` para producir 1 post completo
   - Evalúe si la voz quedó bien — ajuste `me.md` si hace falta

3. **Día 3 — Su oferta**
   - Corra `/landing-page` para mapear su producto o servicio principal
   - Guárdelo en `04 Resources/landing-pages/`

4. **Día 4 — Captación**
   - Corra `/secuencia-email` en modo "Bienvenida", para cuando alguien entre a su lista
   - Corra `/seo-pagina` sobre la URL de la landing para ver los vacíos

5. **Día 5 — Newsletter o caso**
   - Si manda newsletter: `/newsletter`
   - Si quiere documentar un caso: `/case-study`

6. **Día 6 — Investigación estratégica**
   - Corra `/investigacion` sobre algo importante (un competidor, una tendencia, una herramienta)

7. **Día 7 — Revisión**
   - Corra `/asistente` y pida una "revisión semanal" — cierra la semana con claridad

Después de eso, `/asistente` se vuelve el comando principal del día a día. Los otros comandos quedan como especialistas que usted llama cuando los necesita.

---

## Cuando el grafo de Obsidian se desordene

A medida que usted pega notas y trabaja, el grafo se va a llenar de notas sueltas, sin enlaces. Es normal, no es un defecto. Corra `/organizar`: encuentra las notas huérfanas, las enruta a las carpetas correctas, las conecta con wikilinks y archiva lo redundante, sin tocar la estructura del vault ni los hooks. Pregunta antes de mover cuando tenga dudas.

---

## El equipo de subagentes

Este vault es el cerebro. Los **subagentes** son el equipo que trabaja encima de él. Ya vienen en el clon, en `.claude/agents/` — no hay nada que instalar.

| Subagente | Qué hace |
|---|---|
| `vault-keeper` | Lee este vault y responde con contexto histórico, citando el archivo |
| `social-agent` | Redacta respuestas para Telegram, Discord o iMessage con el contexto de sus proyectos |
| `decision-tracker` | Captura decisiones en `03 Intelligence/decisions/`, con el porqué incluido |
| `research-agent` | Auditoría de anuncios, variaciones de copy y plan de medios, solo de fuentes públicas |

Como quedan dentro del vault y no en su carpeta personal, cada vault puede tener su propio equipo, ajustado a su trabajo. Para editar uno, abra el archivo — es markdown, igual que el resto.

---

## Si prefiere montarlo acompañado

Este kit es el sistema entero, gratis. Si prefiere montarlo con alguien al lado, yo doy un entrenamiento 1:1 de 6 clases: lo instalamos en su máquina, le metemos su contexto adentro, conectamos su correo y sus números, y dejamos una automatización corriendo sola. Usted escribe, yo lo guío.

**[Hablemos por WhatsApp](https://wa.me/61414059664)**

---

*Hecho con Claude Code. Distribuido gratuitamente.*
