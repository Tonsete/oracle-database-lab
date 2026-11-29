∑He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E027

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab7-ia.md (junto a lab7-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: el del Lab 6 (lab6-ia.md) no se toca.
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
te paso esto para que me ayudes a hacerlo, el apartado que pone lo de la ia, mi profesor se ha equivocado, queria ponerlo en otro trabajo. de echo acabo de mandarle un correo y me ha confirmado que era para otra y que para esa no aplica
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
sed -i '' "s/E0NN/$ESTUDIANTE/" docs/bitacora/lab7-ia.md
cd ~/oracle-database-lab && source ~/.bashrc
git config --global http.version HTTP/1.1
```
- **Dónde lo usé (parte, script o pregunta):** Parte A (A.1 a A.6)
- **Propósito (para qué lo necesitaba):** adaptar la Parte A, escrita para Ubuntu/WSL, a mi Mac con zsh, y resolver el error del push a GitHub
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera línea cambia el texto E0NN por mi código (E027) dentro del archivo, para que el título de la bitácora lleve mi código. En Mac hay que poner '' después de -i porque el sed del Mac espera ahí el nombre de una copia de seguridad; con '' le digo que no quiero copia y que modifique el archivo directamente. La segunda línea me lleva a la carpeta del repo y carga los alias caso, t6 e incidente que creó instalar.sh. Están en ~/.bashrc, pero mi terminal usa zsh, que no lee ese archivo al abrirse, así que tengo que cargarlos a mano cada vez que abro una terminal nueva. La tercera línea hace que Git use HTTP/1.1 para hablar con GitHub en vez de HTTP/2, porque el push se cortaba con el error "HTTP2 framing layer" y con HTTP/1.1 la subida funciona.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** se ejecuta en el Mac, no en el contenedor; el resultado se ve en el título de docs/bitacora/lab7-ia.md (E027) y en la rama perf/13-optimizacion subida a GitHub

