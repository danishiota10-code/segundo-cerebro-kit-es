---
description: Clona el cerebro de una persona. Investiga fuentes públicas y escribe una nota de estudio con marcos de trabajo, crítica y citas verificadas en 04 Resources/cerebros/
argument-hint: [nombre de la persona]
---

# Clonar cerebro

Vas a escribir una nota de estudio sobre **cómo piensa una persona**, hecha solo con fuentes públicas, en `04 Resources/cerebros/{nombre-apellido}.md`. El nombre llega en `$ARGUMENTS`. Si viene vacío, pregunta quién.

"Clonar" es el nombre del comando, no una promesa. El archivo no es la persona. La regla que lo decide todo: **ninguna frase entre comillas sin fuente verificada.**

## Paso 1: revisar antes de empezar

1. Normaliza el nombre a slug: minúsculas, sin tildes, con guiones (`marco-aurelio`, `elon-musk`).
2. Si `04 Resources/cerebros/{slug}.md` ya existe, léelo completo. El trabajo pasa a ser una **actualización**: completa, corrige, actualiza `sources_checked`. No lo reescribas desde cero.
3. Lee `04 Resources/cerebros/_template.md` y la identidad del usuario: `02 Context/me.md` (modo solo) o `02 Context/operator.md` + `organization.md` (modo empresa). La sección "En tu contexto" depende de eso. Si hay otros archivos de contexto personal en `02 Context/`, léelos también.
4. Si el nombre es ambiguo (dos personas conocidas que se llaman igual), pregunta cuál.

## Paso 2: planear las fuentes

Arma la lista antes de buscar, en tres niveles:

- **Primarias:** lo que la persona escribió, dijo o grabó. Libros, cartas, discursos, entrevistas largas, publicaciones suyas. Para autores antiguos, el texto de la obra en una edición identificada (Project Gutenberg, Wikisource, Perseus).
- **Secundarias confiables:** biografías serias, estudios académicos, reportajes largos.
- **Terceros:** resúmenes, hilos, sitios de citas. Solo sirven para descubrir qué buscar en la fuente primaria.

Prioriza la obra propia. Una frase verificada en el libro vale más que diez en sitios de citas.

## Paso 3: investigar

**La fuente que indique el usuario va primero.** Si pasa un enlace (video, podcast, artículo), empieza por ahí. Un video no se puede ver, pero sí se pueden leer los subtítulos: para YouTube, `python3 -m pip install --user youtube-transcript-api` y `YouTubeTranscriptApi().fetch(video_id, languages=["es", "en"])` devuelven el texto. Una cita tomada de subtítulos automáticos entra como literal, con el aviso de que son automáticos. Si no es YouTube, busca la transcripción oficial o la página del evento. Si no hay transcripción accesible, dilo y usa lo que cubre el video solo como paráfrasis, marcada "sin verificar".

Usa WebSearch y WebFetch. Cuando el texto completo sea de dominio público, bájalo con `curl` a una carpeta temporal fuera del vault y revisa los pasajes con `grep`: es la forma más segura de tener la cita exacta y su ubicación (libro, capítulo, sección).

Reúne:
- Trayectoria y hechos, con fecha.
- Las 2 a 4 ideas centrales, y el **mecanismo** detrás de cada una.
- De 4 a 8 marcos o modelos mentales aplicables, cada uno con su fuente.
- Críticas serias: dónde se equivocó, qué no se puede trasladar, qué dicen los buenos críticos.
- Citas candidatas, cada una con la fuente donde apareció.

## Paso 4: verificar cada cita

Para cada frase candidata a ir entre comillas:
1. Encuéntrala en la fuente primaria o en una edición identificada. Anota obra, sección o página, y la traducción.
2. Si solo aparece en sitios de citas, busca en quoteinvestigator.com y en el texto original. ¿No la encontraste? **No entra con comillas.** Va a "Paráfrasis recurrentes" o sale.
3. Una frase famosa que se le atribuye pero es de otra persona va a "Atribuciones falsas", con el origen real si se conoce.

Cita en otro idioma: mantén el original y pon debajo una traducción libre marcada como nuestra.

## Paso 5: escribir

Sigue la plantilla, sección por sección:
- **Quién es, Cómo piensa, Marcos:** cada marco con **Fuente** y **Aplicar cuando**.
- **Cómo consultarlo:** tabla que va de la situación a lo que la persona miraría primero.
- **En tu contexto:** conecta su pensamiento con situaciones reales del usuario, sacadas de `me.md` y del resto del vault (trabajo, proyectos en `03 Projects/`, metas, familia, valores). Específico, no genérico. Si el vault todavía tiene poco contexto, escribe poco y di qué faltó saber.
- **Dónde no estar de acuerdo:** obligatoria. Incluye la tensión con los valores y la fe que el usuario declaró en `me.md`, cuando exista, sin suavizarla.
- **Fuentes, Nota de verificación:** di qué se verificó, en qué edición, y qué quedó sin verificar.
- **Enlaces para revisar:** obligatoria. Un enlace por cada fuente usada, videos y podcasts incluidos. Confirma que el enlace abre la fuente correcta antes de ponerlo (para YouTube, el oEmbed devuelve el título: `https://www.youtube.com/oembed?url={enlace}&format=json`).
- **Cerebros relacionados:** wikilinks con la ruta completa (`[[04 Resources/cerebros/{slug}|{Nombre}]]`), también para quien todavía no existe.

Frontmatter: `type: cerebro`, `date`, `status: active`, `tags`, `aliases` (nombre completo, variaciones, apellido), `domains`, `sources_checked`.

Escribe en el idioma y el tono que indica `me.md`, sin adornos.

## Paso 6: registrar

1. Actualiza `04 Resources/cerebros/index.md`: una línea en la tabla, con estado "listo, DD/MM/AAAA".
2. Anota una línea con el enlace en el daily de hoy (`01 Daily/YYYY-MM-DD.md`).
3. No pidas permiso para guardar. Guarda e informa.

## Paso 7: informar al usuario

Corto:
- El enlace del archivo.
- Cuántas citas literales se verificaron, y en qué fuente.
- Las 3 ideas más útiles para el usuario ahora.
- Lo que quedó sin verificar.

## Lo que nunca se hace

- Inventar una cita o "mejorar" la frase original.
- Presentar la opinión de un biógrafo como palabras de la persona.
- Escribir en primera persona como si fuera ella. El archivo describe cómo piensa.
- Copiar texto de otro kit de cerebros. Cada cerebro se escribe desde cero a partir de las fuentes.
