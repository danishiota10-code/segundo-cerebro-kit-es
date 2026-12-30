---
type: template
date: 2026-12-30
status: active
tags: [cerebro, template]
---

> Copia en `04 Resources/cerebros/{nombre-apellido}.md`. Quien lo llena es `/clonar-cerebro`. Un cerebro es una nota de estudio sobre cómo piensa la persona, hecha con fuentes públicas. No es la persona, y no se puede poner ninguna frase en su boca sin fuente.

```markdown
---
type: cerebro
date: YYYY-MM-DD
status: active
tags: [cerebro, {dominio-1}, {dominio-2}]
aliases: [{Nombre Completo}, {apodo}, {apellido}]
domains: [{dominio-1}, {dominio-2}]
sources_checked: YYYY-MM-DD
---

> Consúltalo cuando {tipo de decisión}. Una línea sobre por qué esta persona es la referencia en eso.

## Quién es
Papel, época, trayectoria, qué construyó. Fechas y números solo con fuente.

## Cómo piensa
Las 2 a 4 ideas que organizan todo lo que hace. Mecanismo, no eslogan.

## Marcos y modelos mentales
### 1. {Nombre del marco}
**Fuente:** {obra, capítulo/sección, año}
**Aplicar cuando:** {situación}
Qué es y cómo funciona.

## Cómo consultarlo
| Situación | Lo que miraría primero |
|---|---|

## En tu contexto
Dónde toca su pensamiento la vida real del usuario: trabajo, proyectos, metas, familia, valores. Leer `02 Context/me.md` (u `operator.md`) antes de escribir.

## Dónde no estar de acuerdo
Puntos ciegos, contexto que no se traslada, tensiones con los valores y la fe del usuario. Sección obligatoria: un cerebro sin crítica se vuelve adulación.

## Citas literales
> "{texto exacto}" ({obra, sección, traducción/edición})

Solo entra lo verificado en la fuente primaria o en una edición identificada.

## Paráfrasis recurrentes
Posiciones que repite, dichas con palabras nuestras. Marcadas como paráfrasis, sin comillas.

## Atribuciones falsas
Frases que circulan con su nombre y no son suyas, con el origen real cuando se sepa.

## Fuentes
- **Primarias:** lo que escribió, dijo o grabó.
- **Secundarias confiables:** biografías, estudios académicos, entrevistas largas.
- **Terceros:** resúmenes, hilos, sitios de citas. Solo como orientación.

### Enlaces para revisar
- [{Título de la fuente, año}]({url}): un enlace por fuente usada. Videos y podcasts también.

## Nota de verificación
Qué se verificó, en qué edición, y qué quedó sin verificar.

## Cerebros relacionados
- [[04 Resources/cerebros/{otro}|{Otro}]]: en qué coinciden o chocan.
```
