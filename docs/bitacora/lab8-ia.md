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
- **Dónde lo usé (parte, script o pregunta):** docs/bitacora/lab8-respuestas.md, las respuestas de los casos ★ de las Partes B y C (C13, C01, C02, C03, C04, C09 y C14; C05, C06, C12 y C15) y los postmortems de mis incidentes INC-803 e INC-805 de la Parte D
- **Propósito (para qué lo necesitaba):** redactar las respuestas a partir de mis salidas y mis evidencias, con un estilo parecido al mío, y pulir el texto con la skill pulir-texto
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Claude leía las evidencias de cada caso en mi repo y escribía las dos respuestas con mis cifras, mis SID y las rutas de mis evidencias. Después pasaba el texto por pulir-texto, que busca caracteres invisibles o raros y cambia la redacción para que suene más natural sin tocar los datos. Yo leí las respuestas y comprobé que los números coinciden con mis evidencias.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica: es texto, y cada respuesta cita el archivo de evidencia del que salen sus números

## Entrada 3
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
incidente8 --mios
incidente8 INC-803 romper
incidente8 INC-803 pistas
incidente8 INC-803 verificar
t8 bloqueos
t8 locks MOVIMIENTO
t8 fk U8
Alumno E027 (semilla 27). Tus incidentes del Laboratorio 8:
   INC-803  La baja de una cuenta «se queda pensando» y no termina   (prepara: C03 · 8.3.1 · 8.3.2)
   INC-805  La carga masiva falla con ORA-30036   (prepara: C06 · 8.5.3)
== INC-803 · romper · alumno E027 · semilla 27
Roto: la baja de la cuenta 10127 no termina.
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261203T173527Z_INC-803_romper.txt
   Lee el ticket:  incidente8 INC-803 pistas
# INC-803 · La baja de una cuenta «se queda pensando» y no termina

**Ticket (Back office, prioridad alta).** «Damos de baja la cuenta 10127, que no tiene movimientos, y la operación no termina. Las bajas de ayer fueron instantáneas. La cafetería de la oficina está cobrando en otra cuenta en este momento.»

**Lo que ve el usuario.** El DELETE de la cuenta 10127 se queda esperando. Ningún error.

**Por dónde empezar (sin la solución).**
1. `t8 bloqueos`: ¿qué evento espera la baja y quién la bloquea? ¿Qué tiene que ver la cafetería con una cuenta sin movimientos?
2. `t8 locks MOVIMIENTO` y la columna ROW_WAIT_OBJ# de la sesión que espera: ¿sobre qué tabla está la espera?
3. `t8 fk U8`: ¿qué clave ajena no tiene índice? En 26ai la espera aparece como «enq: TX» con petición S(4); en versiones anteriores, como «enq: TM».
4. Arregla la causa (no basta con matar a la cafetería) sin bloquear la tabla en horario de oficina, y termina la baja. Ojo: un `CREATE INDEX ... ONLINE` no bloquea a los demás, pero **espera** a que terminen las transacciones que ya estaban abiertas sobre la tabla. Decide el orden de tus pasos.

**Hecho cuando** `incidente8 INC-803 verificar` encuentre el índice de la FK, nadie espere y la cuenta 10127 esté borrada.

**Caso que lo prepara:** C03 (FK sin índice).
== INC-803 · verificar · alumno E027 · semilla 27
OK    Incidente INC-803 roto para E027 (semilla 27) el 2026-12-03 17:35 · baja de la cuenta 10127
FALLO índice que empieza por MOVIMIENTO.ID_CUENTA (la FK): hay '0', se esperaba '1'
FALLO sesiones esperando (enq: TX o TM): hay '1', se esperaba '0'
FALLO la cuenta 10127 está dada de baja (borrada): hay '1', se esperaba '0'
   evidencia: docs/bitacora/lab8/evidencia/incidentes/20261203T173528Z_INC-803_verificar.txt
!! Aún hay comprobaciones en FALLO: sigue el playbook PB-8

== Árbol de bloqueos (raíz = bloqueador; debajo, quien le espera)

ARBOL                  USUARIO  MODULO     ACCION          STATUS    SEG_ESTADO EVENTO                         OBJETO
---------------------- -------- ---------- --------------- --------- ---------- ------------------------------ ------------
175,33197              U8       INC-803    cafeteria       INACTIVE           6 SQL*Net message from client
  177,23228            U8       INC-803    bajas           ACTIVE             3 enq: TX - row lock contention  MOVIMIENTO

== Bloqueadores raíz y la orden para terminarlos (compruébalo antes: su transacción se DESHARÁ)

ORDEN                                                      LE_ESPERAN
---------------------------------------------------------- ----------
ALTER SYSTEM KILL SESSION '175,33197' IMMEDIATE;                    1

       SID USERNAME   MODULE   TYPE OBJETO           LMODE    REQUEST       BLOCK        SEG
---------- ---------- -------- ---- ---------------- -------- -------- ---------- ----------
       175 U8         INC-803  TX                    X(6)     -                 1          6
       175 U8         INC-803  TM   CUENTA           RX(3)    -                 0          6
       175 U8         INC-803  TM   MOVIMIENTO       RX(3)    -                 0          6

TABLA            RESTRICCION      COLUMNA        PROPUESTA
---------------- ---------------- -------------- --------------------------------------------------------------------------------
CUENTA           SYS_C009158      ID_CLIENTE     CREATE INDEX u8.ix_cuenta_id_cliente ON u8.cuenta (id_cliente) ONLINE;
MOVIMIENTO       FK_MOV_CUENTA    ID_CUENTA      CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
ALTER SYSTEM KILL SESSION '175,33197' IMMEDIATE;
CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;
COLUMN file_name FORMAT A70 NEW_VALUE fichero
SELECT file_name, ROUND(bytes/1048576) AS mb, autoextensible FROM dba_data_files WHERE tablespace_name = 'UNDO_L8';
ALTER DATABASE DATAFILE '&fichero' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;
UPDATE u8.movimiento SET relleno = REVERSE(relleno);
SELECT t.used_ublk, t.used_urec, ROUND(t.used_ublk * 8192 / 1048576, 1) AS mb FROM v$transaction t JOIN v$session s ON s.taddr = t.addr WHERE s.sid = SYS_CONTEXT('USERENV', 'SID');
ROLLBACK;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidentes INC-803 e INC-805, como SYSDBA en FREEPDB1 (docker exec ... sqlplus / as sysdba), y la redacción de los dos postmortems en docs/bitacora/lab8-respuestas.md
- **Propósito (para qué lo necesitaba):** arreglar cada incidente después de diagnosticarlo con el PB-8 y medir cuánto undo necesita la carga del INC-805
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** En el INC-803, la primera línea termina la sesión de la cafetería con su SID y su SERIAL#. Su transacción se deshace y la baja que esperaba puede seguir. La segunda crea el índice que le faltaba a la FK MOVIMIENTO.ID_CUENTA, y con ONLINE no bloquea la tabla mientras se construye. En el INC-805, el COLUMN ... NEW_VALUE guarda en la variable fichero la ruta que devuelve el SELECT del fichero de UNDO_L8. El ALTER DATABASE DATAFILE usa esa ruta para que el fichero pueda crecer de 50 en 50 MB hasta 2 GB. El UPDATE es la misma carga del ticket, sin confirmar. El SELECT de V$TRANSACTION, unido a V$SESSION por TADDR y filtrado por mi propio SID, dice cuántos bloques (USED_UBLK) y registros (USED_UREC) de undo lleva mi transacción, y lo paso a MB con bloques de 8 KB. El ROLLBACK deshace la carga para que la tabla quede como estaba.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261203T173748Z_INC-803_verificar.txt y docs/bitacora/lab8/evidencia/incidentes/20261203T174040Z_INC-805_verificar.txt

## Entrada 4
- **Herramienta:** Claude
- **Prompt (literal, copiado tal cual):**
```text
[FALLO] objetos inválidos en U8: hay '1', se esperaba '0'  -> repasa caso8 --preparar o recompila tu arreglo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT object_name, object_type, status FROM dba_objects WHERE owner = 'U8' AND status = 'INVALID';
EXEC DBMS_UTILITY.COMPILE_SCHEMA(schema => 'U8', compile_all => FALSE)
SELECT name, type, line, text FROM dba_errors WHERE owner = 'U8';
```
- **Dónde lo usé (parte, script o pregunta):** Parte E, verificación final, como SYSDBA en FREEPDB1 (docker exec ... sqlplus / as sysdba)
- **Propósito (para qué lo necesitaba):** quitar el FALLO de objetos inválidos en U8 que dio scripts/lab8/09-verificacion-final.sh
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** El primer SELECT busca los objetos de U8 con STATUS = INVALID, y salió el procedimiento L8_PAGAR. Se quedó inválido porque el observar de C09 hizo un ALTER TABLE sobre PAGO_PENDIENTE, y L8_PAGAR hace un INSERT en esa tabla. Cuando una tabla cambia, Oracle marca como inválido el PL/SQL que depende de ella hasta que se recompila. DBMS_UTILITY.COMPILE_SCHEMA con compile_all => FALSE recompila solo los objetos inválidos de U8. Después repetí el SELECT y el de DBA_ERRORS, y los dos salieron vacíos, así que L8_PAGAR compiló sin errores.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/09-verificacion-final.txt, donde la línea «objetos inválidos en U8 (0)» sale en OK
