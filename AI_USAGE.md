# Declaración de uso de IA

## Herramientas usadas

- **Claude (Anthropic)** — Consultas sobre regex para detección de ruido, estructura del pipeline de normalización y diferencias entre stemming y lemmatización en español con NLTK/spaCy.

## Qué generé con IA

- Regex de emojis (`RE_EMOJI`): pregunté cómo construir una expresión regular que cubra los rangos Unicode de emojis comunes para detección en texto ya que pues es algo no de mi conocimiento.
- Función `normalizar()`: pedí orientación sobre el orden correcto de los pasos (NFC, minúsculas, limpieza HTML/URLs, remoción de diacríticos con NFD + categoría `Mn`, colapsar espacios).
- Comparación stemming vs. lemma: pregunté cómo iterar sobre el corpus con ambos métodos y construir los vocabularios para compararlos.
- Estructura general del pipeline `preprocesar()`: pedí sugerencias para integrar las decisiones (acentos, stopwords, lemmatización) en una sola función reutilizable para el Lab 2.

## Qué entendí y modifiqué yo

- Elegí `quitar_acentos=True` como default después de verificar que el corpus ya viene sin acentos en muchas palabras ("sequia", "cafe"), no solo porque la IA lo sugirió.
- Definí el conjunto `CONSERVAR = {'no', 'sin', 'ni', 'mas', 'muy'}` revisando manualmente la lista de stopwords de spaCy y pensando en qué negaciones e intensificadores cambian el sentido en noticias chiapanecas.
- Redacté las tres justificaciones (acentos, stopwords, stemming/lemma) en mis propias palabras después de analizar las salidas del notebook.
- Agregué el filtro de tokens de un solo carácter en `preprocesar()` porque al revisar los resultados vi que quedaban letras sueltas sin valor semántico.

## Qué NO supe explicar de lo que generó la IA

- No tenía claro por qué el orden de normalización importa (por qué NFC antes de minúsculas y NFD solo al momento de quitar acentos) hasta que probé invertirlo y vi que algunos caracteres compuestos no se descomponían bien.
- La diferencia entre `unicodedata.category(c) == 'Mn'` y filtrar por nombre de carácter no la entendía hasta leer la documentación de las categorías Unicode (Mn = Mark, Nonspacing).