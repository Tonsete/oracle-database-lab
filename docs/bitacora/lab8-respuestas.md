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

Cuando se provocó el caso, la PDB tenía el undo en UNDO_L8, de 10 MB, con AUTOEXTENSIBLE = NO y UNDO_RETENTION = 900. El informe abrió el cursor, leyó 1 fila y se paró 20 segundos. Al seguir leyendo falló con ORA-01555 sobre el segmento _SYSSMU19_1881725080$, en el segundo 20,4 (Elapsed 00:00:20.30). En V$UNDOSTAT, la franja de 17:23 a 17:30 marcaba SSOLDERRCNT = 1, que es justo ese ORA-01555, y NOSPACEERRCNT = 0. MAXQUERYLEN se quedó en 0 en todas las franjas que vi, incluso en observar, después del informe de validar, que duró unos 20 s. Así que aquí no me sirvió para medir el informe, y el dato que lo delata es SSOLDERRCNT. Además, de los 10 MB del undo había 9 MB UNEXPIRED.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173023Z_C05_provocar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173044Z_C05_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T173044Z_C05_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173106Z_C05_observar.txt

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

Lo sufre el lector, el informe de cierre, y lo provoca el que escribe, los lotes. El informe necesita ver MOVIMIENTO como estaba al abrir el cursor, y para eso usa el undo de los cambios que se hacen después. Los lotes cambiaron toda la tabla en 1,01 s con 200 COMMIT, uno cada 1000 filas. Al confirmar, su undo deja de hacer falta para deshacer y Oracle lo puede reutilizar, y con 10 MB fijos lo pisaron los lotes siguientes. Confirmar más a menudo lo empeora. RETENTION GUARANTEE no es gratis porque prohíbe reutilizar el undo UNEXPIRED: el lector queda protegido, pero con un undo pequeño los que escriben se quedan sin sitio y reciben ORA-30036, que es C06. Lo que hizo solucionar fue darle espacio y retención a la vez: 200 MB con autoextensión hasta 2 GB y UNDO_RETENTION = 1800. Con eso el informe de validar leyó las 200000 filas sin error.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173044Z_C05_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T173045Z_C05_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173106Z_C05_validar.txt

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

La carga necesitaba 5651 bloques de undo (USED_UBLK), que con bloques de 8 KB son 44,1 MB. Cuando falló, el undo era UNDO_L8 con 10 MB fijos, de los que 8,4 MB estaban UNEXPIRED y 0,6 MB EXPIRED, así que la carga necesitaba más de cuatro veces lo que había. El UPDATE de las 200000 filas falló a los 0,32 s con «ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8'». V$UNDOSTAT lo apuntó en NOSPACEERRCNT = 1, y los dos undo estaban en NOGUARANTEE.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173108Z_C06_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T173108Z_C06_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173111Z_C06_validar.txt

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

La carga dejaría de ser atómica. Ahora es un solo UPDATE: si falla, Oracle deshace la sentencia entera y la tabla queda como estaba. En lotes con COMMIT, si falla el lote 150, los 149 anteriores ya están confirmados y la tabla queda a medias. Además esta carga hace REVERSE(relleno), y si la relanzo desde el principio las filas ya cambiadas vuelven a quedar como antes, así que tendría que apuntar por dónde iba. También traslada el problema a quien esté leyendo la tabla, con ORA-01555 como en C05. Lo aceptaría si la carga se puede reanudar desde el último lote, si nadie necesita ver la tabla entera de golpe y si no hay sitio para el undo. Si lo hay, prefiero dimensionar el undo para la transacción más grande, 44,1 MB más margen, y hacerla de una vez.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173108Z_C06_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T173109Z_C06_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173111Z_C06_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173116Z_C06_observar.txt

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Después del STARTUP la cuenta 1 tenía 1111 y la cuenta 2 tenía 1000. El cambio de la cuenta 1 se confirmó antes de la caída, y en el COMMIT el LGWR escribe el redo en los ficheros de redo en línea, así que sobrevive aunque el bloque no se hubiera escrito en el datafile. El 2222 de la cuenta 2 no estaba confirmado y se deshizo con el undo. Las líneas del alert log que lo prueban, primero la caída y luego la recuperación al arrancar:

```text
Shutting down Oracle instance (abort) (OS id: 119571).
USER (ospid: 119571): terminating the instance
Instance terminated by USER, PID = 119571
17:31:28 Crash Recovery excluding pdb 2 which was cleanly closed.
17:31:29 Started redo application at
17:31:29 Completed redo application of 51.92MB
17:31:29 Completed crash recovery at
```

Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173123Z_C12_provocar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173124Z_C12_diagnosticar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173131Z_C12_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173132Z_C12_validar.txt

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

Las dos partes van en orden. El roll forward usa el redo en línea para rehacer todo lo que no estaba en los datafiles, también lo no confirmado: aquí aplicó 51,92 MB de redo. Si el redo del 2222 ya había llegado al disco, también se rehace, junto con su undo. Después la base se abre. El rollback usa ese undo para deshacer lo que no tenía COMMIT, y por eso la cuenta 2 volvió a 1000. Lo hacen SMON y las sesiones que se encuentran esas filas, con la base ya abierta. No hubo que restaurar nada porque no se perdió ni se dañó ningún fichero: los datafiles solo estaban sin checkpoint, y para eso bastan el redo en línea y el undo, sin copias ni archivelogs. Bastó con el STARTUP. En observar, ESTIMATED_MTTR daba 3 s.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173131Z_C12_solucionar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173132Z_C12_validar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173132Z_C12_observar.txt

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

El SCN anotado fue 8150630. En ese momento la cuenta 77 tenía 20 movimientos, después del DELETE con COMMIT tenía 0, y con SELECT ... AS OF SCN 8150630 volví a ver los 20 y los recuperé con un INSERT ... SELECT. Al final la cuenta volvió a tener 20. La consulta flashback lee las versiones antiguas del undo, así que solo funciona mientras el undo del DELETE siga ahí. Con UNDO_RETENTION = 900 en UNDOTBS1 contaría con unos 15 minutos, pero sin GUARANTEE eso es un objetivo, y si el undo se llena Oracle puede reutilizarlo antes. Una vez pisado, la consulta daría ORA-01555 y ya no habría forma de recuperarlas sin una copia.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173135Z_C15_provocar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173136Z_C15_entender.txt, docs/bitacora/lab8/evidencia/casos/20261203T173136Z_C15_diagnosticar.txt, docs/bitacora/lab8/evidencia/casos/20261203T173137Z_C15_solucionar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173137Z_C15_validar.txt

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Al meter 20000 filas en la tabla temporal L8_TMP, con TEMP_UNDO_ENABLED = FALSE se generaron 124776 bytes de redo y con TRUE solo 280, unas 445 veces menos. Con FALSE, el undo de la tabla temporal va al undo normal y ese undo sí genera redo. Con TRUE va al tablespace temporal y casi no genera redo. Al cambiar UNDO_TABLESPACE a UNDO_L8B en caliente, los 10 segmentos de UNDOTBS1 quedaron OFFLINE y los 10 de UNDO_L8B, ONLINE. Si el viejo hubiera tenido transacciones abiertas, sus segmentos se habrían quedado PENDING OFFLINE hasta que terminaran, pero no había ninguna y pasaron directamente a OFFLINE.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T173136Z_C15_diagnosticar.txt y docs/bitacora/lab8/evidencia/casos/20261203T173137Z_C15_observar.txt

## Parte D · Incidente 1 · INC-803
- **Síntoma (con números):** La baja de la cuenta 10127, que no tiene movimientos, se quedaba esperando sin dar ningún error. El primer verificar, a las 17:35, dio FALLO en las tres comprobaciones: 0 índices que empezaran por MOVIMIENTO.ID_CUENTA, 1 sesión esperando en enq: TX o TM y la cuenta 10127 todavía sin borrar. Cuando volví a mirar con t8 bloqueos, la baja llevaba 138 s esperando. Evidencia: docs/bitacora/lab8/evidencia/incidentes/20261203T173527Z_INC-803_romper.txt y docs/bitacora/lab8/evidencia/incidentes/20261203T173528Z_INC-803_verificar.txt
- **Pasos del PB-8 seguidos (herramientas y vistas):** Como el síntoma era «no termina y no da error», fui al apartado A del PB-8, el de alguien que espera. En t8 bloqueos la raíz era la cafetería (175,33197), INACTIVE en «SQL*Net message from client», y debajo estaba la baja (177,23228) en «enq: TX - row lock contention» sobre MOVIMIENTO. Con t8 locks MOVIMIENTO vi que la cafetería tenía el TX en X(6) con BLOCK = 1 y la tabla MOVIMIENTO en RX(3). Después t8 fk U8 sacó FK_MOV_CUENTA (MOVIMIENTO.ID_CUENTA) sin índice. Antes de matar a nadie repetí t8 bloqueos, y la cafetería llevaba 141 s INACTIVE con la transacción abierta, así que estaba abandonada.
- **Causa raíz:** La FK de MOVIMIENTO hacia CUENTA no tenía índice. Sin él, para borrar una cuenta Oracle tiene que bloquear la tabla hija entera, y eso choca con cualquier transacción abierta en MOVIMIENTO aunque sea de otra cuenta. Aquí era el INSERT de la cafetería, que estaba sin confirmar. En 26ai esa espera sale como enq: TX con petición S(4), y en versiones anteriores como enq: TM.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER SYSTEM KILL SESSION '175,33197' IMMEDIATE;` y después `CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE;`, las dos en FREEPDB1. El orden importaba, porque un CREATE INDEX ... ONLINE espera a que terminen las transacciones que ya estaban abiertas en la tabla, y la de la cafetería no iba a terminar. Primero terminé solo a la cafetería, con su SID y su SERIAL#. Su INSERT se deshizo, la baja cogió el bloqueo y terminó sola: a los 3 s había 0 sesiones esperando y la 10127 ya no existía. Después creé el índice ONLINE, que tardó 0,39 s y deja que MOVIMIENTO siga recibiendo inserciones en horario de oficina. Matar a la cafetería arregla el síntoma y el índice arregla la causa. Hay que avisar a la cafetería de que su cobro se ha deshecho para que lo repita.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261203T173748Z_INC-803_verificar.txt. El último verificar, el de las 17:37, dio OK en las tres comprobaciones: el índice de la FK existe (1), no queda ninguna sesión esperando (0) y la cuenta 10127 está borrada (0).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Lo que evitaría que se repita es indexar toda FK cuya tabla padre reciba DELETE o UPDATE de la clave. t8 fk U8 sacó otra sin índice, CUENTA.ID_CLIENTE (SYS_C009158), que daría el mismo problema al borrar un cliente, y también la crearía ONLINE. Y la aplicación de la cafetería no debería dejar transacciones abiertas; MAX_IDLE_BLOCKER_TIME sirve de red por si acaso. El precio es que cada índice ocupa espacio y hace algo más lento cada INSERT y cada DELETE en la tabla hija, porque hay que mantenerlo. Comparado con una baja colgada en horario de oficina, lo acepto.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** La carga masiva, un único UPDATE de las 200000 filas de MOVIMIENTO en una transacción, fallaba con ORA-30036 nada más empezar y se deshacía entera. El primer verificar, a las 17:40, dio FALLO en las dos comprobaciones: la carga seguía fallando con ORA-30036 y el undo de la PDB no podía crecer (0). Evidencia: docs/bitacora/lab8/evidencia/incidentes/20261203T174036Z_INC-805_romper.txt y docs/bitacora/lab8/evidencia/incidentes/20261203T174037Z_INC-805_verificar.txt
- **Pasos del PB-8 seguidos (herramientas y vistas):** Un ORA-30036 es el apartado F del PB-8, el del escritor que se queda sin sitio en el undo. Con t8 undo vi que la PDB escribía en UNDO_L8, de 10 MB, con AUTOEXTENSIBLE = NO y MAX_MB 0, y que de esos 10 MB había 8,4 UNEXPIRED y 0,6 EXPIRED. V$UNDOSTAT ya contaba el error en la franja de 17:31 a 17:40 (ORA_30036 = 1). En cambio t8 alert 30 ORA-30036 no devolvió ninguna línea: Oracle le devolvió el error a la sesión de la carga y no lo dejó en el alert log, así que aquí el dato fiable es V$UNDOSTAT. En DBA_DATA_FILES saqué el fichero, /opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf, con 10 MB y sin autoextensión. Para medir la carga la lancé sin confirmar después del arreglo y leí V$TRANSACTION, que es lo que enseña t8 transacciones: USED_UBLK = 5652 bloques y USED_UREC = 211766 registros, 44,2 MB.
- **Causa raíz:** Ayer la carga funcionaba y hoy el undo de la PDB es UNDO_L8, con 10 MB fijos. La transacción más grande, esta carga, necesita 44,2 MB de undo, más de cuatro veces lo que cabe. El undo tiene que tener sitio para la transacción más grande, y este no lo tenía.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;` en FREEPDB1. Elegí ampliar el undo antes que partir la carga. Partirla en lotes con COMMIT le quitaría la atomicidad: si falla a mitad, lo ya confirmado se queda y MOVIMIENTO queda a medias. Además esta carga hace REVERSE(relleno), y si la relanzo desde el principio las filas ya hechas vuelven a quedar como estaban. Con 44,2 MB, dejar que el undo crezca es lo mínimo y la carga sigue siendo una sola transacción. Después del arreglo el UPDATE de prueba tardó 0,63 s, el fichero creció a 60 MB y el ROLLBACK dejó la tabla como estaba.
- **Verificación (archivo de evidencia con todo OK):** docs/bitacora/lab8/evidencia/incidentes/20261203T174040Z_INC-805_verificar.txt. El último verificar, el de las 17:40, dio OK en las dos comprobaciones: la carga masiva cabe en el undo y el undo de la PDB puede crecer (1).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Para que no se repita hay que dimensionar el undo para la transacción más grande con margen, no dejarlo con tamaño fijo y vigilar NOSPACEERRCNT en V$UNDOSTAT. También volvería a UNDOTBS1, que ya es autoextensible (475 MB), en vez de tener dos undo en la misma PDB. El precio es disco: el undo puede llegar a 2 GB, y la carga sigue generando de golpe mucho undo y mucho redo. Si algún día no cupiera ni en 2 GB, entonces sí la partiría, con una tabla de control para poder reanudarla desde el último lote.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El que más se parece a algo que he visto es C04, la actualización perdida: un valor que no cuadraba cuando dos usuarios escribían a la vez. En el caso, tres ingresos de 100 € dejaron la cuenta 400 en 1100 en vez de 1300, y sin ningún error ni ninguna espera. Por eso cuesta tanto verlo: ninguna vista de bloqueos lo detecta y solo aparece si miras el código o los datos. Ahora no haría eso de leer el valor, calcular en la aplicación y escribirlo de vuelta. Si la cuenta cabe en SQL, usaría UPDATE ... SET saldo = saldo + x. Si hay que comprobar algo entre la lectura y la escritura, SELECT ... FOR UPDATE, sabiendo que pone a los ingresos en fila: en validar los tres tardaron 4 s. Y si el usuario se queda pensando delante de la pantalla, control optimista con una columna de versión, para no dejar filas bloqueadas como en C01. También probaría con varias sesiones a la vez, porque con una sola el fallo no sale nunca.
Evidencia: docs/bitacora/lab8/evidencia/casos/20261203T172405Z_C04_entender.txt y docs/bitacora/lab8/evidencia/casos/20261203T172409Z_C04_validar.txt

2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No hice ningún caso sin ★ en este laboratorio.
