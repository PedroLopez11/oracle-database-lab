# Laboratorio 8 · Respuestas · E039

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

Bloqueaba la sesión 218 (serial 43319, ACTION pantalla-ana), en estado INACTIVE desde hacía 15 s (LAST_CALL_ET), con el UPDATE saldo - 10 como última sentencia. Esperaban 3 sesiones (69, 219 y 225: transferencia-1/2/3) en enq: TX - row lock contention. En V$LOCK: 218 tenía el TX en X(6) con BLOCK = 1 y las otras pedían X(6). La fila era la cuenta 1 (Ana). Con WAIT 5, la app recibió ORA-00054 + ORA-40097 a los 5,00 s. 
casos/20261221T123911Z_C01_diagnosticar.txt, casos/20261221T123911Z_C01_entender.txt

2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

No es un problema de aislamiento: es una transacción abierta que el usuario dejó a medias. Ningún nivel de aislamiento libera un bloqueo de fila antes del COMMIT o el ROLLBACK, y reiniciar la base deshace el trabajo de todos para resolver el problema de una sola sesión. Se hizo ALTER SYSTEM KILL SESSION '218,43319' IMMEDIATE (el −10 de Ana se deshace y el saldo queda en 1015). MAX_IDLE_BLOCKER_TIME (26ai, en minutos) termina sola una sesión INACTIVE que bloquea a otras más tiempo del indicado. Valor: 5. casos/20261221T123915Z_C01_solucionar.txt, casos/20261221T123916Z_C01_validar.txt

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.

TX-00070011-0000030E…  proceso 38 sesión 21 holds X | proceso 85 sesión 218 waits X TX-0001001F-0000033D…  proceso 85 sesión 218 holds X | proceso 38 sesión 21 waits X
La sesión 21 tenía bloqueada una cuenta y pedía la otra; la 218, al revés. Es un ciclo. 
casos/20261221T123926Z_C02_diagnosticar.txt

2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

Oracle deshizo solo la sentencia de la víctima (L1, 201→202) y le devolvió ORA-00060. Su manejador hizo ROLLBACK de la transacción. L2 terminó y los saldos quedaron en 1020/980 (suma 2000). Con SELECT … ORDER BY id_cuenta FOR UPDATE, todos bloquean primero la cuenta de menor id, así que no puede haber ciclo: la segunda espera en cola. Resultado: 1010/990 sin ORA-00060.
casos/20261221T123925Z_C02_entender.txt, casos/20261221T123933Z_C02_validar.txt

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?

El DELETE (sesión 21, bajas) esperaba en enq: TX - row lock contention con REQUEST S(4) sobre el TX de la cafetería (sesión 175, INACTIVE). Su ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, donde no toca ninguna fila. FK_MOV_CUENTA (ID_CUENTA) no tenía índice. 
casos/20261221T123944Z_C03_diagnosticar.txt

2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

El CREATE INDEX … ONLINE tardó 0,32 s. Después, el DELETE tardó 0,01 s con el INSERT aún abierto. Lo creé ONLINE para no bloquear el DML de la tabla en horario de oficina; aun así, espera a que terminen las transacciones que ya estaban abiertas.
casos/20261221T123943Z_C03_entender.txt, casos/20261221T123947Z_C03_solucionar.txt, casos/20261221T123955Z_C03_validar.txt

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.

Saldo esperado: 1300. Obtenido: 1100. Sin esperas (0 sesiones en enq: TX).

t0.3 I1 lee 1000 | t0.7 I2 lee 1000 | t1.2 I3 lee 1000
t1.3 I1 escribe 1000+100=1100, COMMIT
t1.7 I2 escribe 1000+100=1100, COMMIT  (pisa a I1)
t2.2 I3 escribe 1000+100=1100, COMMIT  (pisa a I2)

ORA_ROWSCN 8677062 = la última escritura que «ganó». 
casos/20261221T124012Z_C04_entender.txt, casos/20261221T124013Z_C04_diagnosticar.txt

2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

FOR UPDATE (pesimista): es siempre correcto y permite decidir con el valor leído, pero serializa a quienes tocan la fila (los 3 ingresos tardaron unos 3 s). UPDATE atómico (saldo = saldo + x): es lo más rápido y no deja hueco entre leer y escribir, pero solo sirve si no hay que decidir nada con el valor leído. Optimista (columna de versión): no bloquea mientras se piensa, pero si hay conflicto hay que reintentar, y con mucha contención reintenta mucho.
casos/20261221T124018Z_C04_validar.txt

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?

La tabla la tenía la sesión 21, MODULE L8-C09, ACTION cobros, INACTIVE desde hacía 4 s, con LOCKED_MODE RX(3). DDL_LOCK_TIMEOUT = 0, así que el ALTER TABLE falló al instante con ORA-00054 sobre el TM. El SELECT NOWAIT falló con ORA-00054 + ORA-40097 (XID 9.22.888). 
casos/20261221T124026Z_C09_diagnosticar.txt, casos/20261221T124026Z_C09_entender.txt

2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

Con SKIP LOCKED, el segundo cobrador cogió los pagos 3, 4, 5 y 6. Con DDL_LOCK_TIMEOUT = 60, el ALTER TABLE esperó 5,07 s, hasta que terminó el cobro. NOWAIT falla en cuanto la fila está ocupada. WAIT n espera hasta n segundos y después falla. SKIP LOCKED no espera ni falla: salta las filas ocupadas y devuelve las libres. 
casos/20261221T124035Z_C09_solucionar.txt


## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

Antes del arreglo: 1000 / 1000 / 0 (el ROLLBACK se llevó el pago, ORA-02290). Después: 900 / 1100 / 0 y 1 comisión pendiente. ROLLBACK TO deshace solo lo posterior al savepoint (la comisión) y conserva lo anterior (el pago). La transacción sigue abierta: en diagnosticar, DBMS_TRANSACTION.LOCAL_TRANSACTION_ID seguía dando 9.13.886. Solo COMMIT o ROLLBACK la terminan. 
casos/20261221T123826Z_C13_entender.txt, casos/20261221T123842Z_C13_diagnosticar.txt, casos/20261221T123845Z_C13_validar.txt

2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

S2 (SID 69) ya estaba en cola esperando la transacción de S1 (218), no la fila, y sigue esperando hasta que esa transacción termine. S3 llegó nueva, encontró la fila libre y la tomó con NOWAIT. La tabla estaba en TM RX(3) por el UPDATE. SHARE (S, 4) es incompatible con RX y dio ORA-00054. ROW SHARE (RS, 2) es compatible con RX. 
casos/20261221T123842Z_C13_diagnosticar.txt

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?

READ COMMITTED: DIFERENCIA = 500. SERIALIZABLE: 0. READ ONLY: 0 (validar). Cada SELECT es consistente consigo mismo, pero en READ COMMITTED cada sentencia toma su propia foto, y la segunda ya ve el ingreso confirmado entre medias. SERIALIZABLE y READ ONLY fijan una sola foto para toda la transacción.
casos/20261221T124041Z_C14_entender.txt, casos/20261221T124046Z_C14_diagnosticar.txt, casos/20261221T124051Z_C14_validar.txt

2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

Dio ORA-01456: no se puede hacer insert, delete ni update dentro de una transacción READ ONLY. El precio de alargarla es que la foto se reconstruye con undo cada vez más antiguo. Si la retención (900 s) o el espacio no lo cubren, la consulta falla con ORA-01555. 
casos/20261221T124046Z_C14_diagnosticar.txt

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?

UNDO_L8: 10 MB, AUTOEXTENSIBLE NO, UNDO_RETENTION 900 s. El informe falló a los 21,2 s («tras 1 filas»), mientras los lotes terminaron en 1,41 s. En la franja 12:37–12:41 de V$UNDOSTAT, SSOLDERRCNT = 1 (un ORA-01555) y MAXQUERYLEN = 0: la consulta que falló no llegó a quedar registrada como consulta larga. El undo estaba casi todo UNEXPIRED (9 MB). 
casos/20261221T124124Z_C05_entender.txt, casos/20261221T124125Z_C05_diagnosticar.txt

2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

Lo sufre el lector (el informe), pero lo provocan los escritores (los lotes): confirman cada 1000 filas, su undo deja de estar activo y se reutiliza, porque el tablespace no puede crecer. RETENTION GUARANTEE impide reutilizar ese undo UNEXPIRED, así que protege al lector, pero entonces son los escritores los que se quedan sin espacio (ORA-30036).
casos/20261221T124210Z_C05_validar.txt

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.

La carga necesitó 5651 bloques (44,1 MB) de undo (USED_UBLK). Cuando falló (ORA-30036 a los 0,57 s), el undo era de 10 MB fijo (8,4 MB UNEXPIRED, 0,6 EXPIRED), con NOSPACEERRCNT = 1 en V$UNDOSTAT.
casos/20261221T124214Z_C06_entender.txt, casos/20261221T124215Z_C06_diagnosticar.txt, casos/20261221T124240Z_C06_validar.txt

2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

Al partir la carga en lotes con COMMIT, dejaría de ser atómica: si falla a la mitad, una parte queda confirmada y la otra no, y habría que saber reanudarla. Además, los lectores concurrentes tendrían más riesgo de ORA-01555. Lo aceptaría si la carga es idempotente o reanudable (marca de lote o de progreso) y nadie necesita ver el cambio «todo o nada».

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.

Tras arrancar: cuenta 1 = 1111 (confirmada) y cuenta 2 = 1000 (su 2222 no estaba confirmado y se deshizo). Alert log: Shutting down Oracle instance (abort), Instance terminated by USER, Started redo application, Completed redo application of 8.89MB y Completed crash recovery. 
casos/20261221T124312Z_C12_diagnosticar.txt, casos/20261221T124332Z_C12_solucionar.txt, casos/20261221T124334Z_C12_validar.txt

2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

El roll forward aplica todo el redo en línea, incluido lo no confirmado, y deja los bloques como estaban al caer. Después la base se abre y el rollback usa el undo para deshacer las transacciones no confirmadas (SMON o la sesión que tropieza con ellas). No hubo que restaurar porque no se perdió ningún fichero: solo cayó la instancia, y los redo en línea bastan.


## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?

SCN anotado: 8679579. Movimientos de la cuenta 77: 20 antes, 0 después del DELETE y 20 recuperados con INSERT … SELECT … AS OF SCN. Se podían recuperar mientras el undo del DELETE no se reutilizara: como mínimo durante UNDO_RETENTION = 900 s (15 min), sin garantía porque la retención es NOGUARANTEE.
casos/20261221T124255Z_C15_diagnosticar.txt, casos/20261221T124257Z_C15_solucionar.txt, casos/20261221T124258Z_C15_validar.txt

2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

Redo del INSERT de 20 000 filas en la tabla temporal: 124 708 bytes con FALSE y 280 bytes con TRUE. Al cambiar a UNDO_L8B: UNDOTBS1 tenía 10 segmentos OFFLINE y UNDO_L8B 10 ONLINE. Si hubiera transacciones activas en el undo viejo, sus segmentos quedarían PENDING OFFLINE.
casos/20261221T124255Z_C15_diagnosticar.txt


## Parte D · Incidente 1 · INC-8NN

-Síntoma: el DELETE de la cuenta 10139 (0 movimientos) no terminaba, sin error. Verificar daba 3 FALLO (sin índice de la FK, 1 sesión esperando, cuenta sin borrar).

-Pasos del PB-8 (A): t8 bloqueos: la sesión 217 (bajas) esperaba en enq: TX, con ROW_WAIT_OBJ# en MOVIMIENTO, a la 61 (cafeteria, INACTIVE). t8 locks MOVIMIENTO: la 61 tenía TX X(6) y TM RX(3) en MOVIMIENTO. t8 fk U8: FK_MOV_CUENTA (ID_CUENTA) sin índice.

-Causa raíz: la FK MOVIMIENTO.ID_CUENTA sin índice. Borrar en CUENTA obliga a esperar a cualquier transacción abierta en MOVIMIENTO.

-Arreglo: t8 matar 61 (KILL '61,11495'). La baja terminó y se confirmó. Después, CREATE INDEX u8.ix_movimiento_id_cuenta ON u8.movimiento (id_cuenta) ONLINE; (0,92 s). El orden importa: el índice ONLINE habría esperado a la transacción abierta de la cafetería. Solo se mató al bloqueador raíz, no a todas las sesiones.

-Verificación: incidentes/20261221T124421Z_INC-803_verificar.txt (todo OK). Antes del arreglo: incidentes/20261221T124355Z_INC-803_verificar.txt.

-Prevención: indexar toda FK cuya tabla padre reciba DELETE o UPDATE de la clave (t8 fk en las revisiones). Precio: más espacio y algo más de coste en cada INSERT o UPDATE de MOVIMIENTO. La cafetería perdió su apunte sin confirmar y tiene que reintentarlo.

## Parte D · Incidente 2 · INC-8NN

-Síntoma: la carga (UPDATE movimiento SET relleno = REVERSE(relleno), una transacción) fallaba con ORA-30036 en UNDO_L8. Verificar daba 2 FALLO.

-Pasos del PB-8 (F): t8 undo: undo_tablespace = UNDO_L8, 10 MB, AUT = NO, 8,4 MB UNEXPIRED, ORA_30036 = 1 en V$UNDOSTAT. t8 parametros: retención de 900 s. Por C06, la carga necesita unos 44 MB de undo.

-Causa raíz: el undo de la PDB es de 10 MB fijos, menos que la transacción más grande (unos 44 MB).

-Arreglo: ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' RESIZE 200M; y … AUTOEXTEND ON NEXT 50M MAXSIZE 2G;. Amplié en vez de partir la carga para que siga siendo atómica.

-Verificación: incidentes/20261221T124517Z_INC-805_verificar.txt (todo OK). Antes: incidentes/20261221T124432Z_INC-805_verificar.txt.

-Prevención: dimensionar el undo midiendo la transacción más grande en pruebas (USED_UBLK) con margen, y dejarlo autoextensible con un MAXSIZE. Precio: más disco, y una transacción desbocada puede hacer crecer el undo hasta el máximo.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?

El caso C01, en asignaturas cómo Desarrollo de aplicaciones distrubuidas, siempre que trabajábamos con múltiples hilos o 
sesiones que dependían unos de otros para continuar su ejecución era común toparse con ejecuciones que se quedaban colgando
incluso sin errores de compilación por procesos bloqueantes, los recuerdo bien porque eran mucho más difíciles de identificar porque no son errores que el IDE pueda detectar al compilar para chivartelos. 

