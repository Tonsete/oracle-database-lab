He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E027

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->

## Entrada 1
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
ayudame a hacer este laboratorio, sige todas las reglas y usa esta skill /pulir-texto como has usado en el laboratorio 7(en el otro chat de este proyecto)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
cp -r ~/Downloads/"Laboratorio 8 ABD"/P2_Lab8_v1/repo-kit/. .
date +%s%N
git switch -c conc/15-concurrencia
sed -i '' "s/E0NN/$ESTUDIANTE/" docs/bitacora/lab8-ia.md docs/bitacora/lab8-respuestas.md
git add scripts/ docs/plantillas/ docs/bitacora/lab8-ia.md docs/bitacora/lab8-respuestas.md docs/bitacora/lab8/ .gitignore config/.env.example
```
- **Dónde lo usé (parte, script o pregunta):** Parte A (A.1 a A.4), en la terminal 1 del Mac
- **Propósito (para qué lo necesitaba):** adaptar la Parte A a mi Mac, porque la guía está escrita para Ubuntu/WSL, y que el commit del Lab 8 no se lleve un archivo del Lab 5
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera línea copia el kit a mi repo desde Descargas, donde ya lo tenía descomprimido. El /. del final hace que se copie lo de dentro de repo-kit, y las comillas están porque la carpeta tiene espacios en el nombre. La segunda la puse para ver si el date del Mac entiende %N (los nanosegundos). El kit lo usa para apuntar en qué segundo pasa cada línea de las evidencias, y si el Mac no lo entendiera esa columna saldría siempre a 0. Me salieron 19 cifras, así que bien. La tercera crea la rama del Lab 8 con el número de mi Issue, el #15, como en el Lab 7 con perf/13-optimizacion. La cuarta cambia E0NN por E027 en el título de mis dos archivos. En el Mac el sed necesita el '' después de -i, porque si no espera el nombre de una copia de seguridad. La última prepara el commit de la Parte A solo con lo del Lab 8. Me deja fuera docs/bitacora/lab5-respuestas.md, que lo tengo sin subir desde el Lab 5 y que con el git add docs/ de la guía se habría colado en este commit.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** son órdenes del Mac, no del contenedor. Que funcionaron se ve en docs/bitacora/lab8/evidencia/casos/20261203T171428Z_00_preparar.txt (el banco U8 creado con el kit ya copiado y con mi cabecera E027), en el título de docs/bitacora/lab8-ia.md y en la rama conc/15-concurrencia

## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
todo lo que escribas quiero que lo hagas usando esta skill /pulir-texto  y tambien quiero que uses lenguaje humanizado de un estudiante de universidad
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** docs/bitacora/lab8-respuestas.md, las respuestas de los casos ★ de las Partes B y C (C13, C01, C02, C03, C04, C09 y C14; C05, C06, C12 y C15)
- **Propósito (para qué lo necesitaba):** redactar las respuestas a partir de mis salidas y mis evidencias, con un estilo parecido al mío, y pulir el texto con la skill pulir-texto
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Claude leía las evidencias de cada caso en mi repo y escribía las dos respuestas con mis cifras, mis SID y las rutas de mis evidencias. Después pasaba el texto por pulir-texto, que busca caracteres invisibles o raros y cambia la redacción para que suene más natural sin tocar los datos. Yo leí las respuestas y comprobé que los números coinciden con mis evidencias.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica: es texto, y cada respuesta cita el archivo de evidencia del que salen sus números
