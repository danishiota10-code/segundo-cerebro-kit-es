---
description: Reúne el consejo que escogió el usuario. Los cerebros de 04 Resources/cerebros/ opinan sobre una decisión, cada uno desde sus propios marcos, con acuerdos, desacuerdos y síntesis
argument-hint: [decisión o pregunta] [opcional: solo con X, Y, Z]
---

# Consejo

Consulta estructurada a varios cerebros sobre una decisión real del usuario. La pregunta llega en `$ARGUMENTS`. Si viene vacía, pregunta cuál es la decisión.

## Cuándo usarlo

Decisiones con varias dimensiones, donde estrategia, carácter, dinero y personas halan para lados distintos. No sirve para tareas de ejecución con respuesta obvia.

## Paso 1: entender la decisión

1. Reescribe la decisión en una frase.
2. Busca el contexto en el vault antes de convocar a alguien: la identidad en `02 Context/`, el proyecto en `03 Projects/`, la persona en `03 Intelligence/people/`, decisiones anteriores en `03 Intelligence/decisions/`, el daily reciente. Un consejo sin contexto da consejos genéricos.
3. Si es un **dilema personal o moral**, la síntesis abre por la parte moral, antes que la técnica. Un hecho no disuelve la culpa, y nada de absoluciones baratas.

## Paso 2: quién se sienta a la mesa

**Quien escoge el consejo es el usuario, nunca tú.** No agregas, no quitas ni cambias a nadie porque te parezca que combina más con la decisión.

1. **Nombró a alguien para esta decisión** ("solo con Buffett y Jobs"): usa exactamente a esos.
2. **No nombró a nadie:** usa el consejo que armó en `04 Resources/cerebros/index.md`, sección "Mi consejo". **Todos** los que están ahí, en el orden de la tabla.
3. **No tiene consejo armado:** no escojas por él. Lista los cerebros que hay en la carpeta y pregunta quién se sienta a la mesa. Ofrece guardar la elección en "Mi consejo" para las próximas veces.
4. **Alguien del consejo no tiene archivo:** avisa ("Buffett está en su consejo pero todavía no se ha clonado") y ofrece `/clonar-cerebro`. Si el usuario quiere seguir de todos modos, esa voz entra marcada **(sin archivo, de memoria general)** y sin ninguna cita entre comillas.

Si un consejero no tiene nada que aportar sobre esta decisión, entra igual y lo dice en una línea. No desaparece de la mesa.

## Paso 3: leer

Lee **completo** cada archivo escogido antes de escribir su voz. Las citas que se usan salen solo de las secciones "Citas literales" de esos archivos.

## Paso 4: escribir

```
**La decisión:** {una frase}

**Quién está en la mesa:** {nombres, y el marco principal que trae cada uno}

**{Nombre}: {marco}**
{Cómo plantearía la decisión, con su lógica. Sin primera persona inventada.}
- Lo que ve
- Lo que recomendaría, o qué pregunta haría
Base: {marco y sección del archivo}. Cita, si la hay: "{literal}" ({fuente})

{se repite para cada uno}

**En qué coinciden:** lo que dos o más recomiendan por caminos distintos.

**En qué chocan:** las tensiones reales, con el costo de cada lado. No alises el desacuerdo: ahí suele estar la decisión.

{Solo si la pregunta es de sí o no, o de escoger entre opciones. Si no, salta este bloque.}
**Votación:** {marcador, ej.: Sí 4 × No 3, o A 3 · B 2 · C 2}

| Consejero | Voto | Por qué |
|---|---|---|
| {Nombre} | {Sí / No / A / B} | {una o dos líneas, señalando el marco} |

{se repite para cada uno, en el mismo orden de la mesa}

**Qué hacer:**
1. {primer movimiento}
2. {lo que resuelve la tensión principal}
3. {opcional, a más largo plazo}

**Cuidado con:** {el error del que advierte todo el consejo}

**Consultados:** [[04 Resources/cerebros/{slug}|{Nombre}]], ...
```

## Reglas

- **Cada voz suena distinta.** Si todos hablan igual, es una sola voz con varios nombres.
- **Rastreable.** Toda recomendación apunta a un marco del archivo.
- **Sin relleno.** La voz que no tiene qué decir sobre esta decisión habla en una línea, no inventa.
- **Votación cuando la pregunta la pide.** Si la decisión es de sí o no ("¿acepto?", "¿vale la pena?") o de escoger entre opciones ("¿A o B?"), la respuesta trae la explicación de siempre **y** la votación. Cada consejero vota por **una** opción, sin excepción, y el voto coincide con lo que dijo su voz arriba. La condición ("sí, pero solo si...") va en el "por qué", no en el voto. Si las opciones no están claras, lístalas antes de votar. Una pregunta abierta ("¿cómo hago X?") no lleva votación.
- **El marcador no decide.** Muestra para dónde se inclina la mesa y quién quedó en contra. Si hay empate, dilo y nombra la tensión que divide.
- **La última palabra es del usuario.** El consejo aconseja. El usuario decide.
- **Guardar:** si sale una decisión de verdad, regístrala en `03 Intelligence/decisions/YYYY-MM-DD-{slug}.md` con su razonamiento y enlaza los cerebros. Si solo fue exploración, no la guardes.
