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

Con 1 sesión salieron 5,2 llamadas por segundo y una p95 de 218,8 ms. Con 8 sesiones subió a 11 llamadas/s, pero la p95 se fue a 1111 ms. Con 2 sesiones saqué 11,1 llamadas/s y una p95 de 184 ms, o sea que con 2 la web atiende lo mismo que con 8 y los usuarios esperan unas seis veces menos. Yo dejaría el pool en 2 sesiones, que es lo que vale CPU_COUNT, porque más de 2 a la vez no pueden estar trabajando y el resto se queda esperando turno.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T182723Z_C01_entender.txt y docs/bitacora/lab7/evidencia/casos/20261129T183403Z_C01_validar.txt

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

El que más sale con 8 sesiones es resmgr:cpu quantum, con 237 muestras de 328 (un 72,3 %). Las otras 91 son ON CPU. El AAS dio 7,9 y CPU_COUNT es 2, así que había casi 4 sesiones activas por cada CPU. En Oracle Free el gestor de recursos no deja usar más de 2 CPU, y ese evento es el tiempo que una sesión se pasa esperando a que le toque. Por eso la latencia subía tanto aunque el trabajo hecho fuera casi el mismo.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T182802Z_C01_diagnosticar.txt

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.

Con los números de observar: con 1 sesión, 5,2 × 0,187 s da 0,97; con 2 sesiones, 11,1 × 0,1785 s da 1,98; con 8 sesiones, 11 × 0,719 s da 7,9. En los tres sale casi el número de sesiones, así que se cumple. Lo que más me llamó la atención fue el caso de 8: X no puede pasar de unas 11 llamadas/s por las 2 CPU, así que al meter más sesiones lo único que crece es R, el tiempo que pasa cada llamada esperando en la cola.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T183404Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).

Con literales, las 5000 fichas tardaron 1900 ms (0,38 ms cada una) y hubo 5033 hard parses. Según diagnosticar, el 91 % de ese tiempo se fue en analizar las sentencias. Con la variable de enlace :id la misma carga bajó a 150 ms y 28 hard parses, y en la shared pool quedó un solo cursor en vez de 5000. Con CURSOR_SHARING = FORCE sobre la versión de literales tardó 210 ms, también con 28 hard parses. Esos 28 que quedan son de consultas internas de Oracle al diccionario, que tiene que volver a analizar porque cada prueba vacía antes la shared pool.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T185021Z_C03_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T185200Z_C03_validar.txt y docs/bitacora/lab7/evidencia/casos/20261129T185314Z_C03_observar.txt

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

FORCE sirve para salir del paso, pero la aplicación sigue igual de mal. La web manda 5000 textos distintos y Oracle tiene que cambiar el literal por una variable en cada uno, por eso tarda 210 ms y no 150 como con BIND. Además lo hace con todos los literales de la sesión, también con los que usa el optimizador para elegir el plan (por ejemplo un estado que casi nunca aparece), y ahí podría acabar eligiendo un plan peor. Y si se queda puesto, nadie se acuerda de arreglar el código. En V$SQL lo que me lo dejó claro fue ver 5000 SQL_ID distintos con EXECUTIONS = 1 y la misma FORCE_MATCHING_SIGNATURE (14573098645096361820). Con FORCE activado, el texto que guarda Oracle aparece con :"SYS_B_0" en lugar del número.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T185021Z_C03_diagnosticar.txt y docs/bitacora/lab7/evidencia/casos/20261129T185314Z_C03_observar.txt

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?

Antes, con la cuenta de informes, ordenar el millón de pedidos escribía y volvía a leer 5456 bloques en TEMP (42,6 MB), la pasada era 1 PASS y tardaba 2890 ms. Necesitaba 48 MB para ordenar en memoria y solo pudo usar 1 MB. El culpable era el disparador de logon C04_LEGADO: cada vez que se conectaba T6_INF ponía workarea_size_policy = MANUAL y sort_area_size = 1048576, así que la sesión se quedaba con 1 MB aunque la instancia deja hasta 100 MB por operación. Al quitarlo, el informe completo pasó a OPTIMAL (unos 64 MB en memoria), con 0 bloques de TEMP y 780 ms. El TOP 100 bajó a 130 ms, también sin TEMP. En mi equipo quitar el disparador se nota bastante más que en la guía (casi 4 veces más rápido), supongo que porque con Docker en el Mac escribir en disco es más lento.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190111Z_C04_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T190148Z_C04_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261129T190148Z_C04_validar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

Porque para sacar las 100 primeras no hace falta tener el millón de filas ordenadas. Con FETCH FIRST 100 ROWS ONLY Oracle hace un SORT ORDER BY STOPKEY: va leyendo los pedidos y solo se queda con los 100 de mayor importe que lleva hasta ese momento, el resto lo va descartando. Por eso en V$SQL_WORKAREA el TOP 100 sale con 0,0 MB (unos pocos KB). El informe completo, en cambio, tiene que tener todo el millón en memoria a la vez para poder ordenarlo, y eso son entre 48 y 64 MB. Con el límite de 1 MB no cabía y se iba a TEMP; las 100 filas caben siempre.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190224Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.

El predicado es filter(TO_NUMBER("CODIGO_POSTAL")=:B1), y sale en el plan real del cursor 0dbx7196jdajy junto a un TABLE ACCESS FULL sobre PEDIDO. Viene de que la V1 pasa el código postal como NUMBER (en Peeked Binds sale :B1 (NUMBER): 30038), pero la columna es VARCHAR2(5). Para poder compararlos Oracle convierte la columna a número en cada fila, y como el índice IX_T6_PED_CP está hecho sobre el texto, ya no le sirve y se lee la tabla entera. El propio SQL Analysis Report lo avisa diciendo que el predicado sobre CODIGO_POSTAL impide usarlo en un index range scan. Cambiar la columna a NUMBER no me parece buena idea porque se perderían los ceros de delante (03001 se quedaría en 3001).
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190547Z_C07_diagnosticar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

Con la V1 cada búsqueda leía 5227 bloques (casi toda la tabla) y la p95 de la web era 63,9 ms. Con la V2, que recibe el parámetro con el mismo tipo que la columna, bajó a 95 lecturas y 0,8 ms de p95, o sea unas 55 veces menos lecturas y 80 veces menos tiempo. EXPLAIN PLAN no lo vio porque no ejecuta la consulta y trata la variable :CP como si fuera texto, sin saber que la aplicación le iba a mandar un número. Por eso predijo el índice, con el plan 2982358210. Me llamó la atención que la V2 acaba usando justo ese mismo plan: desarrollo había comprobado una consulta que no era la que corría de verdad. Con fechas pasa lo mismo: comparar FECHA_PEDIDO con SYSTIMESTAMP mete un INTERNAL_FUNCTION sobre la columna y recorre la tabla, y con SYSDATE usa el índice.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190455Z_C07_entender.txt, docs/bitacora/lab7/evidencia/casos/20261129T190619Z_C07_validar.txt y docs/bitacora/lab7/evidencia/casos/20261129T190718Z_C07_observar.txt

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

Antes del grupo de columnas, el optimizador estimaba 3 clientes en Ciudad0042 y COM09 y en realidad había 56. Leyendo el plan de dentro afuera, la línea 4 (el índice por ciudad) estima 50 y salen 56, así que ahí va bien. La primera que se separa es la línea 3, el TABLE ACCESS de CLIENTE donde se aplica el filtro de comunidad: 3 estimadas y 56 reales. Las líneas 5 y 6 de PEDIDO estiman bien (unos 10 pedidos por cliente, 10 × 56 ≈ 599), pero los NESTED LOOPS de arriba heredan el error y estiman 30 y 28 filas cuando salen 599. Después de crear el grupo (CIUDAD, COMUNIDAD) y recoger estadísticas, la línea 3 estima 50 (reales 56) y las de arriba 500 y 496 (reales 599). El plan no cambió (sigue siendo el 2405883318) porque las tablas son pequeñas, pero la estimación pasó de fallar unas 19 veces a fallar un 10 %.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T191234Z_C08_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T191601Z_C08_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261129T191602Z_C08_validar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

Porque trata cada columna por su cuenta y supone que son independientes. Con 100 000 clientes, 2000 ciudades y unas 17 comunidades, hace 100 000 × 1/2000 × 1/17 y le salen 2,9 clientes. Pero cada ciudad está en una sola comunidad, así que si ya filtras por ciudad, el filtro de comunidad no quita a nadie y no debería volver a dividir. Con la ciudad sola habría estimado 50, que estaba bastante cerca. Un índice o un histograma no lo arreglan, porque siguen mirando una sola columna. El grupo de columnas crea una columna virtual oculta (SYS_STUBJHRJ63BYYQ61EBQAQU2TM_) que cuenta las combinaciones reales de ciudad y comunidad, y en mi caso salen 2000, una por ciudad.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T190855Z_C08_entender.txt y docs/bitacora/lab7/evidencia/casos/20261129T191628Z_C08_observar.txt

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.

Después de la carga, las estadísticas de CARRITO seguían diciendo 100 filas (analizada a las 19:18:06, justo antes de cargar) y de verdad había 200100. DBA_TAB_MODIFICATIONS contaba 200000 inserts y STALE_STATS estaba en YES. Con 100 filas el optimizador eligió NESTED LOOPS por la clave primaria de PEDIDO, así que entró 200000 veces al índice y otras 200000 a la tabla: 212222 lecturas lógicas en total. En el plan real la línea de CARRITO estimaba 100 y salían 200K. Al recoger solo CARRITO con GATHER_TABLE_STATS y no_invalidate => FALSE, la estimación pasó a 200K, el plan cambió a HASH JOIN y las lecturas bajaron a 5923, unas 36 veces menos. El tiempo solo bajó de 177 a 140 ms porque todo estaba ya en memoria, pero el trabajo que hace la base es muchísimo menor, y con más gente lanzando el informe se notaría bastante más.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T191839Z_C12_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T191931Z_C12_solucionar.txt y docs/bitacora/lab7/evidencia/casos/20261129T191933Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

La recogida automática está activada, pero solo trabaja dentro de las ventanas de mantenimiento: entre semana de 22:00 a 02:00 y el fin de semana una ventana larga. Si la carga termina de madrugada, el informe de primera hora se ejecuta con las estadísticas viejas, y la tarea no las recoge hasta la noche siguiente. Además, en mi caso era domingo y estaba dentro de la SUNDAY_WINDOW, y aun así no había tocado CARRITO, porque la tarea no reacciona justo cuando cambia una tabla. Lo correcto es que el propio proceso que hace la carga recoja las estadísticas de la tabla que acaba de llenar al terminar, con GATHER_TABLE_STATS al final del job, y solo de esa tabla, no de todo el esquema.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T192001Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.

Después del cierre de mes, 135277 pedidos pasaron a E. Había 185277 en total y el optimizador estimaba 250000 porque ESTADO no tenía histograma y repartía igual entre los 4 estados. PEDIDO salía con STALE = YES y la preferencia PUBLISH estaba en TRUE (DBA_TAB_STAT_PREFS). Primero puse PUBLISH a FALSE y recogí con histograma en ESTADO, así que las nuevas se quedaron como pendientes: en DBA_TAB_PENDING_STATS aparecían de las 19:26:22 mientras DBA_TAB_STATISTICS seguía con las de las 19:24:37. Luego las probé solo en mi sesión con optimizer_use_pending_statistics = TRUE, y el EXPLAIN PLAN estimó 185277, justo las reales. Después las publiqué con PUBLISH_PENDING_STATS y volví a poner PUBLISH en TRUE; DBA_TAB_STATISTICS pasó a STALE = NO, DBA_TAB_PENDING_STATS quedó vacía y ESTADO tenía histograma FREQUENCY en DBA_TAB_COL_STATISTICS. Para restaurar está DBA_TAB_STATS_HISTORY, que guarda 31 días. A mí el restore de "hace 60 segundos" me devolvió el histograma FREQUENCY y no NONE como en la guía, porque lancé observar dos horas y media después de publicar y hace un minuto ya estaban las nuevas. Para volver a las de antes tendría que haber restaurado a una hora entre las 19:24:37 y las 19:26:22. Por último, al bloquear con LOCK_TABLE_STATS, DBA_TAB_STATISTICS mostraba STATTYPE_LOCKED = ALL.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T192532Z_C13_diagnosticar.txt, docs/bitacora/lab7/evidencia/casos/20261129T192627Z_C13_solucionar.txt, docs/bitacora/lab7/evidencia/casos/20261129T192628Z_C13_validar.txt y docs/bitacora/lab7/evidencia/casos/20261129T215856Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

Al intentar GATHER_TABLE_STATS sobre PEDIDO con las estadísticas bloqueadas me salió ORA-20005: object statistics are locked (stattype = ALL). Es lo que se busca al bloquear una tabla de trabajo, que ni la tarea automática ni nadie le cambie las estadísticas sin querer. Si de verdad hace falta recogerlas hay dos formas: desbloquear con UNLOCK_TABLE_STATS, recoger y volver a bloquear, o llamar a GATHER_TABLE_STATS con force => TRUE, que recoge aunque estén bloqueadas. Las dos tienen que ser una decisión pensada, no un truco para saltarse el error.
Evidencia: docs/bitacora/lab7/evidencia/casos/20261129T215856Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
