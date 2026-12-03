# Laboratorio 8 · Respuestas · E027

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

La raíz del árbol era la sesión 63,49507 de U8, con la acción pantalla-ana. Estaba INACTIVE en «SQL*Net message from client», que es esperar a que el usuario haga algo, y llevaba 15 segundos así. Debajo había 3 sesiones ACTIVE, las transferencias 1, 2 y 3 (SID 219, 54 y 45), con 12, 11 y 9 segundos en «enq: TX - row lock contention» sobre CUENTA. En V$LOCK la 63 tenía el TX 524301/1835 en X(6) con BLOCK = 1, y las otras tres lo pedían en X(6). La fila era la cuenta 1, la de Ana. Me fijé en que ese TX es la misma transacción que sale en el ORA-40097 de entender, 8.13.1835, porque 524301 = 8 × 65536 + 13.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172011Z_C01_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172011Z_C01_entender.txt

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

Subir el aislamiento no cambia nada, porque el nivel de aislamiento decide qué ven las lecturas y no toca los bloqueos de fila. Con READ COMMITTED o con SERIALIZABLE, un UPDATE sobre una fila bloqueada espera igual a que la otra transacción acabe. Reiniciar la base sí quitaría el bloqueo, pero tirando las sesiones de todo el mundo, y las tres transferencias, que aún no habían confirmado, también se perderían. Además volvería a pasar, porque la causa es que la aplicación deja una transacción abierta mientras el usuario piensa. Lo correcto fue matar solo a la 63,49507. Las transferencias confirmaron y la cuenta 1 acabó en 1015 = 1000 + 3 × 5. El -10 de Ana se deshizo con su sesión y habría que avisarla. MAX_IDLE_BLOCKER_TIME es un parámetro de 26ai, en minutos, que corta sola a una sesión INACTIVE que lleva más de ese tiempo bloqueando a otras. Le puse 5, y observar lo devolvió a 0 para que el resto de casos puedan provocar sus bloqueos.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172015Z_C01_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T172016Z_C01_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172017Z_C01_observar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

```text
                                          ------------Blocker(s)-----------  ------------Waiter(s)------------
Resource Name                             process session holds waits serial  process session holds waits serial
TX-0001000F-0000054E-CE55E246-00000000         87     209     X        23279      93     219           X  32795
TX-00030012-00000765-CE55E246-00000000         93     219     X        32795      87     209           X  23279
```

Cada fila es un bloqueo TX, la transacción de una sesión. En la primera, la sesión 209 tiene el TX 0001000F-0000054E en X y la 219 lo espera en X. En la segunda pasa lo contrario: la 219 tiene el suyo y la 209 lo espera. Por el código de L8_TRANSFERIR, cada lote ya había bloqueado su cuenta de origen con el primer UPDATE y se quedó esperando la de destino, que era justo el origen del otro. Uno tenía la 201 y pedía la 202, y el otro tenía la 202 y pedía la 201. Ninguno podía seguir, así que Oracle rompió el ciclo con un ORA-00060 en L1, a los 6,1 segundos de provocar.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172337Z_C02_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172330Z_C02_provocar.txt

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshizo solo la sentencia de la víctima, el segundo UPDATE de L1, que según el ORA-06512 es la línea 5 de L8_TRANSFERIR. Su transacción siguió abierta con el primer UPDATE hecho. Fue el manejador del lote, con su ROLLBACK, el que deshizo la transferencia entera. Por eso en entender salieron 1020 y 980: solo entró la transferencia de 20 € de L2, la suma siguió en 2000 y faltaba la de L1. Con el orden fijo, las dos transferencias bloquean primero las dos cuentas ordenadas por id, la 201 y luego la 202, con SELECT ... ORDER BY id_cuenta FOR UPDATE. La que llega después se queda esperando en la 201 sin tener nada bloqueado, y así no se puede cerrar ningún ciclo. En validar no hubo ningún ORA-00060, las dos dieron OK y los saldos quedaron en 1010 y 990. L2 terminó a las 17:23:42, dos segundos después que L1, porque esperó su turno en vez de chocar.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172330Z_C02_provocar.txt, docs/bitacora/lab8/evidencia/casos/20261203T172330Z_C02_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T172338Z_C02_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T172342Z_C02_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172342Z_C02_observar.txt

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El DELETE de la cuenta 10003 (la sesión 209, la de bajas) esperaba en «enq: TX - row lock contention» a la 219, que era la cafetería, con REQUEST = S(4) sobre su TX. ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, una tabla en la que el DELETE no tocaba ninguna fila, porque la 10003 tenía 0 movimientos. Esa es la firma de una FK sin índice en 26ai. En versiones anteriores, y en muchas preguntas de examen, sale como «enq: TM - contention» con un TM S(4) sobre la tabla hija. La consulta de FK sin índice lo confirmó: FK_MOV_CUENTA, de MOVIMIENTO.ID_CUENTA a PK_CUENTA, no era el principio de ningún índice. Sin ese índice Oracle tiene que bloquear la tabla hija entera para borrar en la padre, y eso choca con cualquier transacción abierta en MOVIMIENTO, aquí el INSERT de la cuenta 55 que la cafetería no había confirmado.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172351Z_C03_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T172352Z_C03_diagnosticar.txt

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

Antes del índice el DELETE no terminaba. Cuando lo miré en entender llevaba 3 segundos esperando, y siguió así hasta que solucionar terminó las dos sesiones, porque la cafetería no confirmaba. Después de crear IX_MOV_CUENTA sobre MOVIMIENTO(ID_CUENTA), en validar el mismo DELETE con un INSERT abierto en la hija tardó 00:00:00.00 y no quedó ninguna sesión esperando. El índice lo creé ONLINE porque en producción la tabla de movimientos recibe inserciones todo el rato. Un CREATE INDEX normal bloquea la tabla para el DML mientras se construye, y con ONLINE se puede seguir insertando. Aquí tardó 0,54 s. Eso sí, ONLINE sigue esperando a que acaben las transacciones que ya estaban abiertas.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172351Z_C03_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T172355Z_C03_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T172401Z_C03_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172402Z_C03_observar.txt

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

Esperaba 1300 (1000 + 3 × 100) y salió 1100. Los tres ingresos leyeron el saldo antes de que ninguno escribiera:

```text
0,2 s  I1 lee 1000
0,6 s  I2 lee 1000
1,0 s  I3 lee 1000
1,2 s  I1 escribe 1000 + 100 = 1100 y hace COMMIT
1,6 s  I2 escribe 1000 + 100 = 1100 y hace COMMIT (pisa el ingreso de I1)
2,0 s  I3 escribe 1000 + 100 = 1100 y hace COMMIT (pisa el de I2)
```

Cada uno escribe un valor absoluto calculado con un saldo que ya no era el bueno, y el último que escribe gana. No hubo ningún error ni ninguna espera: en diagnosticar salieron 0 sesiones en enq: TX. El ORA_ROWSCN de la fila (7145385, a las 17:24:04) solo dice cuándo fue el último cambio, el del ingreso que ganó.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172405Z_C04_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T172405Z_C04_diagnosticar.txt

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

Con SELECT ... FOR UPDATE, que es lo que aplicó solucionar, el primero bloquea la fila al leer y los demás esperan a que haga COMMIT. Gano que el saldo sale bien (1300 en validar) y que las comprobaciones antifraude se pueden hacer entre la lectura y la escritura. Pierdo concurrencia: los tres ingresos tardaron 4 s porque se hicieron uno detrás de otro, y si alguien deja la fila bloqueada mientras piensa vuelvo al problema de C01. El UPDATE atómico (saldo = saldo + 100) no lee el saldo antes. La base suma sobre el valor actual, así que ningún ingreso pisa a otro y la fila está bloqueada el menor tiempo posible. El precio es que el cálculo tiene que caber en el UPDATE y no puedo usar el saldo leído para las comprobaciones. El control optimista con una columna VERSION lee sin bloquear y escribe con WHERE version = :v_leida. Si actualiza 0 filas, alguien cambió la fila antes y hay que reintentar. No deja bloqueos mientras el usuario piensa, que va bien en una web, pero necesita la columna nueva y lógica de reintento, y si hay mucha contención reintenta mucho.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172405Z_C04_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T172409Z_C04_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172409Z_C04_observar.txt

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

Cuando el ALTER TABLE falló, PAGO_PENDIENTE la tenía la sesión 55, con MODULE L8-C09 y ACTION cobros. Estaba INACTIVE desde hacía 4 segundos y su LOCKED_MODE era RX(3), el que deja un FOR UPDATE o un DML. El ALTER necesita la tabla en exclusiva y eso choca con RX. DDL_LOCK_TIMEOUT valía 0, que es el valor por defecto y significa no esperar nada, así que falló a los 0,2 segundos con ORA-00054 sobre el TM de la tabla. El segundo trabajador también falló al instante con su NOWAIT, en este caso con ORA-00054 + ORA-40097 y el XID del cobro, 8.15.1838.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172650Z_C09_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T172650Z_C09_diagnosticar.txt

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

Con SKIP LOCKED el segundo cobrador se llevó los pagos 3, 4, 5 y 6 (30, 40, 50 y 60 €) y se saltó el 1 y el 2, que tenía reservados el proceso de cobros. El ALTER TABLE con DDL_LOCK_TIMEOUT = 60 esperó 5,13 segundos: se quedó en cola hasta que el cobro terminó, en el segundo 5,2, y entonces dio «Table altered». NOWAIT falla en el momento con ORA-00054 si la fila está bloqueada. WAIT n espera como mucho n segundos y luego da el mismo error, como el WAIT 5 de C01, que falló a los 5,00 s. SKIP LOCKED ni espera ni falla: te devuelve solo las filas libres, y eso es lo que permite que varios trabajadores saquen pagos de la misma cola sin estorbarse. DDL_LOCK_TIMEOUT viene a ser el WAIT n de los DDL, en segundos.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172657Z_C09_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T172658Z_C09_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172011Z_C01_entender.txt

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes del arreglo el pago dio ORA-02290 (CK_SALDO_NO_NEGATIVO), porque la comisión dejaba la 503 en -2. El ROLLBACK del manejador deshizo también el pago, así que las cuentas se quedaron en 1000 / 1000 / 0. Con el SAVEPOINT antes_comision el mismo pago dejó la 501 en 900 y la 502 en 1100. La 503 siguió en 0 y la comisión quedó apuntada en PAGO_PENDIENTE (id 7, 2 €). El UPDATE que falla ya lo deshace Oracle solo, porque un error deshace la sentencia. Lo que hace ROLLBACK TO es dejar la transacción como estaba en el savepoint, con los dos UPDATE del pago dentro. No la termina: eso solo lo hacen COMMIT o ROLLBACK. Lo comprobé en diagnosticar, donde después del ROLLBACK TO la 501 seguía en 900 y DBMS_TRANSACTION.LOCAL_TRANSACTION_ID todavía devolvía 2.16.1865.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T171658Z_C13_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T171714Z_C13_validar.txt, docs/bitacora/lab8/evidencia/casos/20261203T171714Z_C13_observar.txt y docs/bitacora/lab8/evidencia/casos/20261203T171713Z_C13_diagnosticar.txt

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

En el bloque 2 de diagnosticar, S1 hizo el ROLLBACK TO en el segundo 3,4, pero en el 6,1 la sesión 54 (S2) seguía en «enq: TX - row lock contention» con BLOCKING_SESSION = 209, que era S1. S3 llegó en el 6,3 y cogió la 502 con FOR UPDATE NOWAIT sin esperar nada. S2 no tuvo la fila hasta el 10,4, cuando S1 terminó con ROLLBACK. Lo que pasa es que S2 se había puesto en cola detrás del bloqueo TX de la transacción de S1, y ese bloqueo dura hasta que la transacción acaba aunque la fila ya esté libre. S3 es nueva, mira la fila, la ve libre y se la queda. En V$LOCK la tabla CUENTA estaba en modo TM RX(3) por el UPDATE de la sesión 209. SHARE(4) choca con RX, así que con NOWAIT dio ORA-00054 al instante. ROW SHARE(2) convive con RX y devolvió «Table(s) Locked».
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T171713Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

Con READ COMMITTED salió DIFERENCIA=500, y con SERIALIZABLE y con READ ONLY salió 0. Cada consulta por separado es consistente, pero en READ COMMITTED cada SELECT ve lo confirmado al empezar esa sentencia. La primera suma fue en el segundo 0,2 y la segunda en el 3,2, y el ingreso de 500 € se confirmó en medio, en el 1,3, así que la segunda suma ya lo vio. Con SERIALIZABLE o READ ONLY toda la transacción ve la foto de cuando empezó, que Oracle rehace con el undo, y las dos sumas cuadran. Ninguno de los dos bloqueó a W: el ingreso se confirmó igual y la cuenta 1 acabó en 1500.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172702Z_C14_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T172706Z_C14_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172709Z_C14_validar.txt

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

El UPDATE dio «ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction». El precio de alargar una transacción READ ONLY es que su foto se va haciendo vieja, y para rehacer los bloques que otros cambian después Oracle necesita el undo de todos esos cambios. En mi PDB el undo está en UNDOTBS1 con UNDO_RETENTION = 900, y eso no es una garantía: si hace falta espacio, Oracle puede reutilizar ese undo antes. Si un informe largo necesita un undo que ya se ha pisado, falla con ORA-01555 (snapshot too old), que es lo que pasa en C05.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172706Z_C14_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T172709Z_C14_observar.txt

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
