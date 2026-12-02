# Laboratorio 7 · Respuestas · E027

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?

Con 1 sesión la web atendió 5,2 llamadas por segundo con una p95 de 218,8 ms. Al subir a 8 sesiones llegó a 11 llamadas/s, pero la p95 se disparó hasta 1111 ms. Con 2 sesiones saqué 11,1 llamadas/s y 184 ms de p95. Atiende lo mismo que con 8 y el usuario espera unas seis veces menos. Recomiendo un pool de 2 sesiones, lo que vale CPU_COUNT, porque con 2 CPU no pueden trabajar más de 2 a la vez y las demás solo esperan turno.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T182723Z_C01_entender.txt y docs/bitacora/lab7/evidencia/casos/20261129T183403Z_C01_validar.txt

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

Con 8 sesiones domina resmgr:cpu quantum. Salieron 237 muestras de 328, un 72,3 %, y las otras 91 fueron ON CPU. El AAS dio 7,9 con CPU_COUNT 2, casi cuatro sesiones activas por CPU. En Oracle Free el gestor de recursos limita la instancia a 2 CPU y este evento mide lo que una sesión espera hasta que le toca. Por eso la latencia subía tanto mientras el trabajo hecho apenas cambiaba.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T182802Z_C01_diagnosticar.txt

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Hice las tres cuentas con los números de observar. Con 1 sesión, 5,2 × 0,187 s = 0,97. Con 2, 11,1 × 0,1785 s = 1,98. Con 8, 11 × 0,719 s = 7,9. Las tres dan casi el número de sesiones, así que la ley se cumple. La tanda de 8 es la que más dice: X se queda en unas 11 llamadas/s porque no hay más CPU, y al añadir sesiones lo único que crece es R, el tiempo que cada llamada pasa en la cola.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T183404Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Con literales, las 5000 fichas tardaron 1900 ms, 0,38 ms cada una, con 5033 hard parses, y diagnosticar mostró que el 91 % del tiempo se iba en analizar. Con la variable de enlace :id la misma carga bajó a 150 ms y 28 hard parses. En la shared pool quedó un cursor en lugar de 5000. Con CURSOR_SHARING = FORCE sobre la versión de literales tardó 210 ms, también con 28 hard parses. Esos 28 vienen de consultas internas de Oracle al diccionario, que hay que volver a analizar porque cada prueba vacía antes la shared pool.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T185021Z_C03_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T185200Z_C03_validar.txt y docs/bitacora/lab7/evidencia/casos/20261129T185314Z_C03_observar.txt

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

FORCE alivia el problema sin arreglar la aplicación. La web sigue mandando 5000 textos distintos y Oracle cambia el literal por una variable en cada uno, por eso tarda 210 ms frente a los 150 de BIND. También cambia todos los literales de la sesión, incluidos los que el optimizador necesita para elegir plan, como un estado que casi nunca aparece, y con esos podría escoger uno peor. Y si se queda puesto, nadie vuelve a acordarse del código. En V$SQL lo vi claro con 5000 SQL_ID distintos, todos con EXECUTIONS = 1 y la misma FORCE_MATCHING_SIGNATURE, 14573098645096361820. Con FORCE activado, el texto guardado lleva :"SYS_B_0" donde antes iba el número.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T185021Z_C03_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261129T185314Z_C03_observar.txt

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Con la cuenta de informes, ordenar el millón de pedidos escribía y volvía a leer 5456 bloques de TEMP, 42,6 MB, en una pasada (1 PASS), y tardaba 2890 ms. Necesitaba 48 MB y solo pudo usar 1 MB. La culpa era del disparador de logon C04_LEGADO, que al conectarse T6_INF ponía workarea_size_policy = MANUAL y sort_area_size = 1048576. La sesión se quedaba con 1 MB aunque la instancia permite hasta 100 MB por operación. Sin el disparador, el informe completo pasó a OPTIMAL con unos 64 MB en memoria, 0 bloques de TEMP y 780 ms, y el TOP 100 bajó a 130 ms, también sin TEMP. En mi equipo quitar el disparador ganó mucho más que en la guía, casi 4 veces; supongo que es porque con Docker en el Mac escribir en disco es más lento.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190111Z_C04_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T190148Z_C04_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261129T190148Z_C04_validar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

Para sacar las 100 primeras no hace falta ordenar el millón. Con FETCH FIRST 100 ROWS ONLY Oracle hace un SORT ORDER BY STOPKEY: va leyendo pedidos, se queda con los 100 de mayor importe que lleva hasta el momento y descarta el resto. Por eso en V$SQL_WORKAREA el TOP 100 aparece con 0,0 MB, unos pocos KB. El informe completo necesita tener el millón entero en memoria para ordenarlo, entre 48 y 64 MB, y con el límite de 1 MB acababa en TEMP. Las 100 filas caben siempre.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190224Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

El predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1) y sale en el plan real del cursor 0dbx7196jdajy, junto a un TABLE ACCESS FULL sobre PEDIDO. La V1 pasa el código postal como NUMBER (en Peeked Binds aparece :B1 (NUMBER): 30038) y la columna es VARCHAR2(5). Para compararlos, Oracle convierte la columna a número fila a fila. El índice IX_T6_PED_CP está construido sobre el texto, así que deja de servir y se lee la tabla entera. El SQL Analysis Report también lo avisa al decir que el predicado sobre CODIGO_POSTAL impide usarla en un index range scan. Cambiar la columna a NUMBER tampoco me convence, porque 03001 se quedaría en 3001.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190547Z_C07_diagnosticar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

Con la V1 cada búsqueda leía 5227 bloques, casi la tabla entera, y la p95 de la web era 63,9 ms. La V2 recibe el parámetro con el tipo de la columna y bajó a 95 lecturas y 0,8 ms de p95, unas 55 veces menos lecturas y 80 menos de tiempo. EXPLAIN PLAN no ejecuta la consulta y trató :CP como texto sin saber que la aplicación mandaría un número, así que predijo el índice con el plan 2982358210. Curiosamente, la V2 acaba usando ese mismo plan. Desarrollo había comprobado una consulta distinta de la que corría en producción. Con fechas pasa igual: comparar FECHA_PEDIDO con SYSTIMESTAMP mete un INTERNAL_FUNCTION sobre la columna y se recorre la tabla, y con SYSDATE entra por el índice.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190455Z_C07_entender.txt, docs/bitacora/lab7/evidencia/casos/20261129T190619Z_C07_validar.txt y docs/bitacora/lab7/evidencia/casos/20261129T190718Z_C07_observar.txt

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

Antes del grupo de columnas el optimizador estimaba 3 clientes en Ciudad0042 y COM09, y había 56. Leyendo el plan de dentro afuera, la línea 4, el índice por ciudad, estima 50 y salen 56, y ahí todo cuadra. La primera que se separa es la línea 3, el TABLE ACCESS de CLIENTE donde se aplica el filtro de comunidad, con 3 estimadas y 56 reales. Las líneas 5 y 6 de PEDIDO estiman bien, unos 10 pedidos por cliente (10 × 56 ≈ 599), pero los NESTED LOOPS de arriba heredan el error y esperan 30 y 28 filas cuando salen 599. Con el grupo (CIUDAD, COMUNIDAD) creado y las estadísticas recogidas, la línea 3 pasó a 50 (reales 56) y las de arriba a 500 y 496 (reales 599). El plan siguió siendo el 2405883318 porque las tablas son pequeñas. Lo que cambió fue el error de estimación, que bajó de unas 19 veces a un 10 %.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T191234Z_C08_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T191601Z_C08_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261129T191602Z_C08_validar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

El optimizador trata cada columna por separado y da por hecho que son independientes. Con 100 000 clientes, 2000 ciudades y unas 17 comunidades calcula 100 000 × 1/2000 × 1/17 ≈ 2,9. Pero cada ciudad pertenece a una sola comunidad, así que filtrar por comunidad después de la ciudad no quita a nadie y no debería volver a dividir. Solo con la ciudad habría estimado 50, bastante cerca de la realidad. Un índice o un histograma no lo arreglan porque siguen mirando una columna cada vez. El grupo de columnas crea una columna virtual oculta, SYS_STUBJHRJ63BYYQ61EBQAQU2TM_, que cuenta las combinaciones reales de ciudad y comunidad; en mi caso salen 2000, una por ciudad.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190855Z_C08_entender.txt y docs/bitacora/lab7/evidencia/casos/20261129T191628Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

Después de la carga, las estadísticas de CARRITO seguían en 100 filas (analizada a las 19:18:06, justo antes de cargar) y había 200100. DBA_TAB_MODIFICATIONS contaba 200000 inserts y STALE_STATS marcaba YES. Con 100 filas el optimizador eligió NESTED LOOPS por la clave primaria de PEDIDO, y entró 200000 veces al índice y otras tantas a la tabla, 212222 lecturas lógicas en total. En el plan real, la línea de CARRITO estimaba 100 y salían 200K. Recogí solo CARRITO con GATHER_TABLE_STATS y no_invalidate => FALSE. La estimación pasó a 200K, el plan cambió a HASH JOIN y las lecturas bajaron a 5923, unas 36 veces menos. El tiempo apenas bajó, de 177 a 140 ms, porque todo estaba ya en memoria; con varios usuarios lanzando el informe a la vez la diferencia se notaría mucho más.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T191839Z_C12_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T191931Z_C12_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261129T191933Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

La recogida automática está activada, pero solo trabaja en las ventanas de mantenimiento: entre semana de 22:00 a 02:00, y el fin de semana en una ventana larga. Si la carga acaba de madrugada, el informe de primera hora corre con las estadísticas viejas y la tarea no las recoge hasta la noche siguiente. Además era domingo, estaba dentro de la SUNDAY_WINDOW y aun así no había tocado CARRITO, porque la tarea no reacciona en el momento en que cambia una tabla. Quien debe recoger es el propio proceso de carga, con un GATHER_TABLE_STATS al final del job y solo de la tabla que acaba de llenar.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T192001Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

Tras el cierre de mes, 135277 pedidos pasaron a E. En total había 185277 y el optimizador estimaba 250000, porque ESTADO no tenía histograma y repartía por igual entre los 4 estados. PEDIDO salía con STALE = YES y la preferencia PUBLISH en TRUE (DBA_TAB_STAT_PREFS). Primero puse PUBLISH a FALSE y recogí con histograma en ESTADO. Las estadísticas nuevas se quedaron pendientes: DBA_TAB_PENDING_STATS mostraba las de las 19:26:22 mientras DBA_TAB_STATISTICS seguía con las de las 19:24:37. Las probé solo en mi sesión con optimizer_use_pending_statistics = TRUE y el EXPLAIN PLAN estimó 185277, exactamente las reales. Luego las publiqué con PUBLISH_PENDING_STATS y devolví PUBLISH a TRUE. DBA_TAB_STATISTICS pasó a STALE = NO, DBA_TAB_PENDING_STATS quedó vacía y DBA_TAB_COL_STATISTICS mostraba un histograma FREQUENCY en ESTADO. Para restaurar está DBA_TAB_STATS_HISTORY, con 31 días de historial. El restore de hace 60 segundos me devolvió FREQUENCY y no NONE como en la guía, porque lancé observar dos horas y media después de publicar y en ese minuto ya regían las nuevas. Para volver a las anteriores tendría que haber restaurado a una hora entre las 19:24:37 y las 19:26:22. Al final, con LOCK_TABLE_STATS, DBA_TAB_STATISTICS mostraba STATTYPE_LOCKED = ALL.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T192532Z_C13_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T192627Z_C13_solucionar.txt, docs/bitacora/lab7/evidencia/casos/20261129T192628Z_C13_validar.txt y docs/bitacora/lab7/evidencia/casos/20261129T215856Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

Al lanzar GATHER_TABLE_STATS sobre PEDIDO con las estadísticas bloqueadas salió ORA-20005: object statistics are locked (stattype = ALL). Es justo lo que se busca al bloquear una tabla de trabajo, que ni la tarea automática ni nadie le cambie las estadísticas por descuido. Si de verdad hay que recogerlas, se puede desbloquear con UNLOCK_TABLE_STATS, recoger y volver a bloquear, o llamar a GATHER_TABLE_STATS con force => TRUE, que recoge aunque estén bloqueadas. En los dos casos tiene que ser una decisión pensada y explicada.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T215856Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?

Antes, cada apertura del panel hacía 5260 lecturas lógicas y tardaba 10,2 ms para enseñar 2056 pedidos de un millón, con un TABLE ACCESS FULL. Existía un índice sobre ESTADO, pero sin histograma el optimizador cree que hay 250000 pedidos en P y no le compensa, y ningún índice juntaba estado, canal y fecha. Creé IX_T6_C14_PEND sobre (estado, canal, fecha_pedido), con las igualdades delante y la fecha al final por ser un rango, y lo creé INVISIBLE. Con el índice ya hecho, el EXPLAIN PLAN seguía en FULL y nadie lo usaba. Activé optimizer_use_invisible_indexes = TRUE solo en mi sesión y el panel pasó a INDEX RANGE SCAN con 116 lecturas. Como la prueba salió bien lo hice VISIBLE, y el panel real quedó en 118 lecturas y 0,46 ms por apertura, unas 45 veces menos lecturas. La estimación sigue en 24429 filas aunque sean 2056, porque el índice solo cambia el camino de acceso y las estadísticas son las mismas.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T161130Z_C14_entender.txt, docs/bitacora/lab7/evidencia/casos/20261130T173911Z_C14_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261130T174052Z_C14_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261130T174054Z_C14_validar.txt

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

Cambiar el canal de 20000 pedidos generó 9007 KB de redo con el índice sin mantener, y 10402 KB tanto con el índice INVISIBLE como con el VISIBLE. La cifra es idéntica. Que sea invisible solo impide que el optimizador lo use para leer; Oracle lo sigue actualizando en cada INSERT, UPDATE o DELETE, y en mi caso eso supuso un 15 % más de redo. Ponerlo invisible sirve para probarlo antes de publicarlo, o para retirarlo un tiempo antes de borrarlo y ver si alguien lo echa de menos. Mientras exista, su mantenimiento se paga igual.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T174151Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

El SLI es la p95 de la búsqueda por código postal que registra la web en T6.APP_LOG, y el SLO acordado es p95 < 20 ms. Con la V1, 3 sesiones durante 120 s dieron una p95 de 50,7 ms (p50 de 37,6) y 6217 búsquedas, así que incumplía. Esa carga quedó encerrada entre las instantáneas AWR 208 (22:06:50) y 209 (22:08:51), y antes de tocar nada registré la línea base ANTES: 0dbx7196jdajy con el plan 2571571058, 37,68 ms y 4883 lecturas por ejecución. Con la V2 repetí la misma carga entre dos instantáneas nuevas. La p95 bajó a 2,18 ms y se atendieron 28459 búsquedas. En AWR la V2 sale con 94 lecturas y 0,69 ms por ejecución. Mi equipo es más rápido que el de la guía y la V1 ya iba por 50 ms en vez de 381, pero incumplía el SLO igual.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T220853Z_C17_entender.txt, docs/bitacora/lab7/evidencia/casos/20261130T221207Z_C17_validar.txt y docs/bitacora/lab7/evidencia/casos/20261130T221238Z_C17_observar.txt

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

ASH me dijo quién y en qué: 253 de las unas 300 muestras de la carga eran de 0dbx7196jdajy en ON CPU. AWR, en el intervalo de la instantánea 208 a la 209, la puso como la sentencia de más tiempo, con 5943 ejecuciones, 224 s y 4883 lecturas por ejecución. Por encima salía un DECLARE con 265 s, pero es el bucle PL/SQL que lanza las búsquedas y su tiempo incluye el de ellas. ADDM, en mi caso, no dio ningún hallazgo ("There are no findings to report"), con 288 s de DB time y 2,38 sesiones activas de media. Creo que mi carga no llegó a los umbrales que usa para dar algo por problema, porque apenas hubo esperas de CPU. Ninguna de las tres explica por qué la sentencia es lenta. Eso lo dio el plan real, con TABLE ACCESS FULL y filter(TO_NUMBER("CODIGO_POSTAL")=:B1), el mismo fallo de tipos que en C07. El único cambio fue desplegar la V2 de la búsqueda, cuyo parámetro es VARCHAR2 en lugar de NUMBER. No toqué índices, hints ni estadísticas, así que la mejora solo puede venir de ahí.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T220928Z_C17_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261130T221004Z_C17_solucionar.txt

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.

El lunes el informe usaba el plan 1767728868, un INDEX RANGE SCAN sobre IX_T6_PED_ESTADO, con 194 lecturas por ejecución y 2,8 ms. El martes, después de la recogida nocturna, el mismo SQL_ID 8hn59jfgw00y7 pasó al plan 2571571058, un TABLE ACCESS FULL de PEDIDO con 5227 lecturas y 13,5 ms. La recogida se hizo con la preferencia METHOD_OPT = FOR ALL COLUMNS SIZE 1 y se llevó el histograma de ESTADO, así que el optimizador pasó a estimar 250000 pedidos en P en vez de 20000. Cargué el plan del lunes desde AWR (instantáneas 212 a 213) con DBMS_SPM.LOAD_PLANS_FROM_AWR. Quedó como línea base SQL_PLAN_0a27u7nan424ba00b9863, aceptada y activa, con ORIGIN = MANUAL-LOAD-FROM-AWR. Con ella el informe volvió al plan 1767728868 y a 192 lecturas por ejecución sin tocar las estadísticas. ESTADO sigue sin histograma y la estimación sigue en 250K, pero el optimizador está obligado a usar el plan aceptado.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T221412Z_C18_entender.txt, docs/bitacora/lab7/evidencia/casos/20261130T221446Z_C18_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261130T221559Z_C18_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261130T221600Z_C18_validar.txt

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

El optimizador seguía prefiriendo el recorrido completo, así que lo guardó en la historia del plan como SQL_PLAN_0a27u7nan424b95a18d93, con ACCEPTED = NO y ORIGIN = AUTO-CAPTURE, y no lo usa. En la evolución, Oracle ejecutó los dos planes con la cuenta T6_APP y los comparó. El plan nuevo no pasó el criterio de beneficio (failed the benefit criterion, con un factor de 0,12264) y se quedó sin aceptar. SPM solo acepta un plan nuevo cuando demuestra que mejora al que ya funciona. Lo que queda pendiente es la causa: la preferencia METHOD_OPT de PEDIDO sigue en SIZE 1 y cada recogida nocturna volverá a quitar el histograma. Hay que cambiar esa preferencia para que ESTADO tenga histograma y recoger con el ciclo con red de C13 en una ventana de cambios. Después se puede revisar si la línea base sigue haciendo falta.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T221635Z_C18_observar.txt

## Parte G · Incidente 1 · INC-608
- **Síntoma (con números):** El informe de pedidos en estado P (SELECT COUNT(*), SUM(importe), MAX(fecha_pedido) FROM t6.pedido WHERE estado = 'P') pasó a leer la tabla entera después del mantenimiento nocturno. El optimizador estimaba 250000 filas para P y hay 20000. La avería se rompió el 30-11-2026 a las 22:20 UTC y el primer verificar dio tres FALLO: la estimación, el histograma de ESTADO en NONE y la preferencia METHOD_OPT en SIZE 1.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí el PB-3 (el plan cambió). Con t6 estad PEDIDO vi que las estadísticas eran recientes (22:20:29, STALE = NO) y no estaban bloqueadas, así que no era un caso de estadísticas viejas como C12. ESTADO no tenía histograma y su DENSITY era 0,25, de ahí la cuarta parte de la tabla. La preferencia METHOD_OPT de PEDIDO, que t6 estad saca con DBMS_STATS.GET_PREFS, era FOR ALL COLUMNS SIZE 1. En el historial de DBA_TAB_STATS_HISTORY estaba la recogida de las 22:20:29, la que se llevó el histograma.
- **Causa raíz:** La preferencia METHOD_OPT de T6.PEDIDO estaba en FOR ALL COLUMNS SIZE 1. La recogida nocturna la respetó y borró el histograma de ESTADO. Sin él, el optimizador volvió a suponer el mismo número de filas para los 4 estados y eligió TABLE ACCESS FULL para un valor que solo tiene 20000.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** En la terminal 2, conectado a FREEPDB1:

  ```sql
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS ESTADO SIZE 254')
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'PUBLISH', 'FALSE')
  EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'PEDIDO')
  ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
  EXPLAIN PLAN FOR SELECT COUNT(*), SUM(importe), MAX(fecha_pedido) FROM t6.pedido WHERE estado = 'P';
  SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(format => 'BASIC +ROWS +COST'));
  ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
  EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'PEDIDO')
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'PUBLISH', 'TRUE')
  ```

  Cambié la preferencia solo para ESTADO. Poner SIZE AUTO en todas las columnas habría cambiado las estimaciones de otras consultas sobre PEDIDO sin necesidad. Recogí con el RB-2: primero como pendientes y probándolas solo en mi sesión, donde el plan pasó a INDEX RANGE SCAN de IX_T6_PED_ESTADO con 20000 filas estimadas y coste 241 (plan 1767728868), y luego las publiqué. Un RESTORE_TABLE_STATS habría devuelto el histograma hoy, pero con la preferencia en SIZE 1 la siguiente recogida lo habría vuelto a quitar. Al pegar el bloque, la última orden (PUBLISH a TRUE) no llegó a ejecutarse; la lancé otra vez sola y lo comprobé con DBMS_STATS.GET_PREFS.
- **Verificación (archivo de evidencia con todo OK):** El segundo verificar salió con las tres líneas en OK: 20000 filas estimadas para P (reales 20000), histograma FREQUENCY en ESTADO y METHOD_OPT = FOR ALL COLUMNS SIZE 1 FOR COLUMNS ESTADO SIZE 254. Después t6 estad PEDIDO mostraba PUBLISH = TRUE y ninguna estadística pendiente. Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261130T222030Z_INC-608_romper.txt, docs/bitacora/lab7/evidencia/incidentes/20261130T222031Z_INC-608_verificar.txt (antes), docs/bitacora/lab7/evidencia/incidentes/20261130T223456Z_INC-608_verificar.txt (después), docs/bitacora/lab7/evidencia/herramientas/20261130T222107Z_t6-estad.txt (t6 estad antes) y docs/bitacora/lab7/evidencia/herramientas/20261130T223457Z_t6-estad.txt (t6 estad después)
- **Prevención (qué evitaría que se repita):** La preferencia ya conserva el histograma de ESTADO en cualquier recogida, también en la automática de cada noche. Cambiar preferencias de estadísticas debería tratarse como un cambio de configuración, con revisión, porque afecta a todos los planes de la tabla. Después de cada mantenimiento conviene revisar con t6 estad los histogramas de las columnas que usan los informes. Si hiciera falta proteger además el plan de este informe, se puede cargar una línea base con SPM (RB-4), como en C18.

## Parte G · Incidente 2 · INC-610
- **Síntoma (con números):** Varias pantallas de la web iban lentas a la vez desde la visita del consultor. La búsqueda por código postal en su versión buena (la V2, SQL_ID 53mx77snb43uw) había pasado del plan 2982358210, con 94 lecturas por ejecución en AWR, al plan 2571571058, un TABLE ACCESS FULL de PEDIDO con 6019 lecturas y 18,9 ms por ejecución. La avería se rompió el 30-11-2026 a las 22:37 UTC y el primer verificar dio tres FALLO.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí el PB-3. t6 salud salió en verde, con AAS 0 y sin carga, así que no era un problema de capacidad. t6 top 5 elapsed puso arriba la V2 con 6019 lecturas por ejecución. Con t6 plan 53mx77snb43uw vi el FULL con la variable ya en VARCHAR2 ('30038'), el predicado filter("CODIGO_POSTAL"=:B1) sin ninguna conversión y 91 filas estimadas: ni era un problema de tipos como en C07 ni de estimación. La historia en AWR (instantáneas 210 y 211) tenía el plan del índice. Como habían cambiado varias consultas a la vez, busqué un parámetro en V$SYSTEM_PARAMETER. Filtrando por ISDEFAULT = 'FALSE' no salía nada raro, porque esa columna solo refleja el fichero de parámetros del arranque. Con ISMODIFIED <> 'FALSE' apareció optimizer_index_cost_adj = 6900 (MODIFIED), y V$SPPARAMETER lo tenía también guardado en el SPFILE.
- **Causa raíz:** El consultor dejó optimizer_index_cost_adj = 6900 en la PDB FREEPDB1, en memoria y en el SPFILE. El parámetro escala el coste de los accesos por índice y por defecto vale 100. Con 6900 cada acceso por índice le parecía al optimizador 69 veces más caro, y en todas las sentencias de la PDB prefería recorrer la tabla entera.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** En la terminal 2, conectado a FREEPDB1: ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE = BOTH; Usé RESET y no SET a 100 para quitar el valor también del SPFILE y dejar el parámetro como si nadie lo hubiera tocado. Con SET quedaría fijado a mano y no seguiría los cambios del valor por defecto. Lo hice a nivel de PDB porque un ALTER SESSION solo habría arreglado mi sesión y la web seguiría igual. Después comprobé en V$SYSTEM_PARAMETER que volvía a 100 con ISMODIFIED = FALSE.
- **Verificación (archivo de evidencia con todo OK):** El segundo verificar salió con las tres líneas en OK: optimizer_index_cost_adj = 100 en FREEPDB1, sin valor en el SPFILE y la V2 usando IX_T6_PED_CP. t6 plan 53mx77snb43uw muestra otra vez el plan 2982358210 con INDEX RANGE SCAN, coste 94 y 197 lecturas por ejecución en las 20 búsquedas de la verificación, frente a las 6019 de antes. Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261130T223728Z_INC-610_romper.txt, docs/bitacora/lab7/evidencia/incidentes/20261130T223730Z_INC-610_verificar.txt (antes), docs/bitacora/lab7/evidencia/incidentes/20261130T224148Z_INC-610_verificar.txt (después), docs/bitacora/lab7/evidencia/herramientas/20261130T223731Z_t6-salud.txt (t6 salud), docs/bitacora/lab7/evidencia/herramientas/20261130T223732Z_t6-top.txt (t6 top), docs/bitacora/lab7/evidencia/herramientas/20261130T224015Z_t6-plan.txt (t6 plan antes) y docs/bitacora/lab7/evidencia/herramientas/20261130T224150Z_t6-plan.txt (t6 plan después)
- **Prevención (qué evitaría que se repita):** Los parámetros del optimizador de la PDB no deberían cambiarse sin un cambio aprobado y una prueba con carga, y cualquier ajuste se prueba antes con ALTER SESSION en una sola sesión. Conviene revisar de forma periódica V$SYSTEM_PARAMETER por ISMODIFIED y V$SPPARAMETER por ISSPECIFIED. También ayuda tener guardada una línea base de los planes de las pantallas críticas, en AWR o con SPM (RB-4), para detectar enseguida un cambio de planes en bloque como este.

## Parte G · Incidente 3 · INC-611
- **Síntoma (con números):** El listado de pedidos de los clientes de Ciudad1531 en COM02 usaba un plan pensado para muy pocas filas. El optimizador estimaba 3 clientes y había 39, y los NESTED LOOPS de encima esperaban 30 y 28 filas cuando salían 403 pedidos. La avería se rompió el 30-11-2026 a las 22:44 UTC y el primer verificar dio dos FALLO: la estimación (3 frente a 39) y que no existía la extensión (CIUDAD, COMUNIDAD).
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí el PB-2, comparando E-Rows con A-Rows. Con t6 estad CLIENTE vi que las estadísticas eran recién recogidas (22:44:23, STALE = NO), que CIUDAD tenía 2000 valores distintos y COMUNIDAD 18, y que el bloque de extensiones estaba vacío. Ejecuté el listado en la terminal 2 con GATHER_PLAN_STATISTICS y lo leí con DISPLAY_CURSOR en formato ALLSTATS LAST (SQL_ID csbcs6tvjfjau, plan 2763311425). De dentro afuera, el índice por ciudad estimaba 50 y salían 39, y la primera línea que se separaba era el TABLE ACCESS de CLIENTE con el filtro de COMUNIDAD, con 3 estimadas y 39 reales. Las líneas de PEDIDO cuadraban (10 × 39 ≈ 403). El plan salía como adaptativo, pero eso solo corrige el método de unión durante la ejecución y la estimación seguía en 3.
- **Causa raíz:** Había desaparecido la extensión (CIUDAD, COMUNIDAD) de T6.CLIENTE y la recogida posterior se hizo sin ella. Las dos columnas están correlacionadas porque cada ciudad pertenece a una sola comunidad, pero sin el grupo de columnas el optimizador las trata como independientes y multiplica: 100000 × 1/2000 × 1/18 ≈ 3.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** En la terminal 2, conectado a FREEPDB1:

  ```sql
  SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD,COMUNIDAD)') AS extension FROM dual;
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CLIENTE', 'PUBLISH', 'FALSE')
  EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE')
  ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
  EXPLAIN PLAN FOR SELECT * FROM t6.cliente c WHERE c.ciudad = 'Ciudad1531' AND c.comunidad = 'COM02';
  SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(format => 'BASIC +ROWS'));
  ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
  EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'CLIENTE')
  EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CLIENTE', 'PUBLISH', 'TRUE')
  ```

  Un índice o un histograma no lo arreglan, porque siguen describiendo una columna cada vez. El grupo de columnas crea la columna virtual oculta SYS_STUBJHRJ63BYYQ61EBQAQU2TM_, que cuenta las combinaciones reales de ciudad y comunidad. Recogí con el RB-2: con las estadísticas pendientes y solo en mi sesión el EXPLAIN PLAN ya estimaba 50 clientes, y entonces las publiqué. No toqué otras columnas ni la preferencia METHOD_OPT. Igual que en el INC-608, la última orden (PUBLISH a TRUE) se quedó sin ejecutar al pegar el bloque; la lancé sola y comprobé con DBMS_STATS.GET_PREFS que quedaba en TRUE.
- **Verificación (archivo de evidencia con todo OK):** El segundo verificar salió con las dos líneas en OK: 50 clientes estimados en Ciudad1531 / COM02 (reales 39) y la extensión (CIUDAD, COMUNIDAD) con estadísticas. Después t6 estad CLIENTE mostraba la extensión SYS_STUBJHRJ63BYYQ61EBQAQU2TM_ con 2000 valores distintos, PUBLISH = TRUE y nada pendiente. Evidencia: docs/bitacora/lab7/evidencia/incidentes/20261130T224423Z_INC-611_romper.txt, docs/bitacora/lab7/evidencia/incidentes/20261130T224425Z_INC-611_verificar.txt (antes), docs/bitacora/lab7/evidencia/incidentes/20261130T224836Z_INC-611_verificar.txt (después), docs/bitacora/lab7/evidencia/herramientas/20261130T224426Z_t6-estad.txt (t6 estad antes) y docs/bitacora/lab7/evidencia/herramientas/20261130T224838Z_t6-estad.txt (t6 estad después)
- **Prevención (qué evitaría que se repita):** Las extensiones de estadísticas son configuración y no deberían borrarse en un mantenimiento sin revisión. Conviene tener su creación en un script del repositorio para poder recrearlas si se reconstruye la tabla. Con DBMS_STATS.SEED_COL_USAGE y REPORT_COL_USAGE se pueden descubrir los grupos de columnas que necesita la carga real. Mientras la extensión exista, la recogida con la preferencia FOR ALL COLUMNS SIZE 1 también la mantiene al día, como se ve en t6 estad después del arreglo.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.

El cambio con más mejora y menos riesgo fue el de la búsqueda por código postal (C07 y C17): pasar el parámetro como VARCHAR2 en lugar de NUMBER. Es una línea en la firma del procedimiento de la aplicación y solo afecta a esa sentencia, sin tocar índices, estadísticas ni parámetros de la base. Con la misma carga de C17, 3 sesiones durante 120 s, la p95 bajó de 50,7 a 2,18 ms, las búsquedas atendidas pasaron de 6217 a 28459 y en AWR las lecturas por ejecución bajaron de 4883 a 94. Otros arreglos ganaron algo parecido, como el índice de C14 (de 5260 a 118 lecturas), pero un índice nuevo ocupa espacio y en mi caso añadía un 15 % de redo a cada escritura. Recoger estadísticas o tocar parámetros, en cambio, puede mover los planes de muchas consultas a la vez, como pasó en el INC-610.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261130T221207Z_C17_validar.txt, docs/bitacora/lab7/evidencia/casos/20261130T221238Z_C17_observar.txt y docs/bitacora/lab7/evidencia/casos/20261130T174151Z_C14_observar.txt

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

No hice ninguno de los casos sin ★.
