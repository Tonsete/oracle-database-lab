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

## Entrada 2
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
has usado esta skill para las respuestas? /pulir-texto ? si es que no, quiero que la apliques en todas
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** docs/bitacora/lab7-respuestas.md: las respuestas de los 10 casos ★, los postmortems de INC-608, INC-610 e INC-611 y la reflexión de la Parte H
- **Propósito (para qué lo necesitaba):** redactar las respuestas y los postmortems a partir de mis números y mis evidencias, y pulir el texto con la skill pulir-texto
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Claude escribió el texto de cada respuesta con las salidas que yo le pegaba de cada fase: mis cifras, mis SQL_ID, mis planes y las rutas de mis evidencias. Después lo pasó por pulir-texto, que comprueba que no haya caracteres invisibles y cambia la redacción sin tocar los datos. Yo revisé que las cifras coinciden con mis evidencias.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica: es texto; cada respuesta cita el archivo de evidencia del que salen sus números

## Entrada 3
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
t6 estad PEDIDO
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** las órdenes de arreglo de los tres incidentes, copiadas en el campo «Arreglo aplicado» de cada postmortem en docs/bitacora/lab7-respuestas.md (DBMS_STATS.SET_TABLE_PREFS, GATHER_TABLE_STATS con PUBLISH = FALSE, PUBLISH_PENDING_STATS, ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE = BOTH y DBMS_STATS.CREATE_EXTENDED_STATS)
- **Dónde lo usé (parte, script o pregunta):** Parte G, incidentes INC-608, INC-610 e INC-611, en la terminal 2 (SQL*Plus en FREEPDB1)
- **Propósito (para qué lo necesitaba):** arreglar cada incidente después de diagnosticarlo con su playbook
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** En el INC-608 cambia la preferencia METHOD_OPT de PEDIDO para que ESTADO conserve su histograma, recoge las estadísticas como pendientes, las prueba en mi sesión y las publica. En el INC-610 quita optimizer_index_cost_adj de la memoria y del SPFILE de la PDB para que vuelva a su valor por defecto, 100. En el INC-611 vuelve a crear el grupo de columnas (CIUDAD, COMUNIDAD) de CLIENTE y recoge sus estadísticas con el mismo ciclo de pendientes.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/incidentes/20261130T223456Z_INC-608_verificar.txt, docs/bitacora/lab7/evidencia/incidentes/20261130T224148Z_INC-610_verificar.txt y docs/bitacora/lab7/evidencia/incidentes/20261130T224836Z_INC-611_verificar.txt

## Entrada 4
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
[FALLO] FRA al 88 % -> repasa t6 fra --liberar
[FALLO] hay archivos de la base o trazas en Git -> repasa .gitignore
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** `t6 fra --liberar`, `git ls-files '*.ora' | xargs git rm --cached` y la regla `*.ora` añadida al final de .gitignore
- **Dónde lo usé (parte, script o pregunta):** Parte H, verificación final, en la terminal 1 dentro de la rama perf/13-optimizacion
- **Propósito (para qué lo necesitaba):** quitar los dos FALLO que dio scripts/lab7/09-verificacion-final.sh
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera orden usa RMAN para borrar los archivelogs de más de una hora, y la FRA pasa del 88 % al 2 %. La segunda deja de seguir en Git los cuatro pfiles (.ora) que guardé como evidencia en los labs 4 y 6, pero no los borra del disco. La regla del .gitignore impide que vuelvan a entrar.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/herramientas/20261130T225313Z_t6-fra.txt y docs/bitacora/lab7/evidencia/09-verificacion-final.txt
