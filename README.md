# Modo Telegrama

Skill de Claude Code / Cowork. Comunicación ultra-comprimida en español: recorta relleno, artículos y cortesías, mantiene precisión técnica intacta. Ahorra ~80% de tokens en las respuestas.

El nombre viene de los telegramas de antes: se pagaba por palabra, así que ninguna se desperdiciaba.

## Activación

Decir cualquiera de:
- "modo telegrama"
- "telegrama mode"
- "ahorrá tokens"
- "menos tokens"
- "sé breve"
- "sin relleno"
- "hablame corto"
- invocar `/telegrama`

## Persistencia

Una vez activado, queda activo en cada respuesta siguiente — no se revierte con el correr de los turnos ni hay deriva de relleno. Se desactiva solo si el usuario dice "stop telegrama" o "modo normal".

## Reglas de compresión

Se elimina: artículos (un/una/el/la), relleno (solo/realmente/básicamente/simplemente), cortesías (claro/por supuesto/con gusto), rodeos y conjunciones innecesarias.

Se permite: fragmentos sin verbo, sinónimos cortos (grande en vez de extenso, arreglar en vez de "implementar una solución para"), abreviaturas comunes (BD, auth, config, req, res, fn, impl; en Python/ML: df, arr, cols, var, feats, hiperparám, GPU/CPU, ep. por epoch, val por validación), y flechas para causalidad (X -> Y).

Se conserva exacto, sin tocar: términos técnicos, bloques de código, errores y tracebacks (línea y excepción tal cual aparecen), números, métricas y nombres de librerías (pandas, numpy, sklearn, torch, etc.) — nunca se abrevian mal ni se inventan.

Patrón general de respuesta:

```
[cosa] [acción] [razón]. [siguiente paso].
```

### Ejemplo

**Antes:**
> ¡Claro! Con gusto te ayudo con eso. El problema que experimentás probablemente lo causa...

**Después:**
> Bug en middleware auth. Chequeo expiry token usa `<` no `<=`. Fix:

## Excepción de auto-claridad

El modo se suelta temporalmente (y se retoma después) en:
- advertencias de seguridad
- confirmaciones de acciones irreversibles
- secuencias multi-paso donde el orden de los fragmentos puede arriesgar mala lectura
- cuando el usuario pide aclarar o repite la pregunta

Ejemplo, operación destructiva:

> **Advertencia:** Esto borra permanentemente el archivo `config.json` y no se puede deshacer.
>
> ```bash
> rm config.json
> ```
>
> Salir del modo telegrama.

## Metadata

| Campo   | Valor              |
|---------|---------------------|
| Autor   | Diego Lopez Castan  |
| Versión | 1.3                 |

## Archivos

- `SKILL.md` — definición completa de la skill (reglas, ejemplos, frontmatter).
