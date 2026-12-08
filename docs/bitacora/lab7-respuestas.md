# Laboratorio 7 · Respuestas · E039

## 1-

1 sesión: 6.6 llamadas/s, p95 177.5 ms. 2 sesiones: 12.1 llamadas/s, p95 225 ms. 8 sesiones: 11.0 llamadas/s, p95 1266.3 ms. Recomiendo 2 sesiones (CPU_COUNT = 2): con 2 se atienden más llamadas que con 8 y con mucha menos latencia.

Evidencia: casos/20261208T202828Z_C01_entender.txt, casos/20261208T203738Z_C01_validar.txt

## 2-

Domina «resmgr:cpu quantum» (74.6 %). Es la espera de turno de CPU del Resource Manager: Oracle Free limita la instancia a 2 CPU y el resto de sesiones hace cola.

Evidencia: casos/20261208T202848Z_C01_diagnosticar.txt

## 3-
1 sesión: 6.6 × 0.1467 s ≈ 1.0
2 sesiones: 12.1 × 0.1627 s ≈ 2.0
8 sesiones: 11.0 × 0.7083 s ≈ 7.8

Se cumple en las tres medidas.

Evidencia: casos/20261208T203748Z_C01_observar.txt

## 4-
Literales: 5047 hard parses y 3700 ms.
Variables de enlace: 31 hard parses y 260 ms.
CURSOR_SHARING = FORCE: sin datos (falta la evidencia de C03_observar).

Evidencia: casos/20261208T210253Z_C03_solucionar.txt, casos/20261208T210339Z_C03_validar.txt

## 5-

FORCE no corrige la aplicación, que sigue enviando literales: Oracle los cambia por variables del sistema en cada llamada. En V$SQL lo delatan muchos SQL_ID distintos con la misma FORCE_MATCHING_SIGNATURE. En tu evidencia esa consulta salió vacía.

Evidencia: casos/20261208T210228Z_C03_diagnosticar.txt

## 6-
Antes: 5456 bloques de TEMP, 1 PASS y 7570 ms.
Después, informe completo: 0 bloques, OPTIMAL y 810 ms.
Después, TOP 100: 0 bloques, OPTIMAL y 110 ms.

El disparador de logon ponía WORKAREA_SIZE_POLICY = MANUAL y SORT_AREA_SIZE = 1 MB.

Evidencia: casos/20261208T210414Z_C04_diagnosticar.txt, casos/20261208T210546Z_C04_observar.txt

## 7-

El TOP 100 solo guarda 100 filas en memoria (necesita KB). El informe completo ordena 1 000 000 de filas y necesita 48 MB, que no caben en el 1 MB impuesto.

Evidencia: casos/20261208T210546Z_C04_observar.txt

## 8-

filter(TO_NUMBER("CODIGO_POSTAL")=:B1)

La V1 pasa un NUMBER contra una columna VARCHAR2, así que Oracle convierte la columna y no puede usar el índice.

Evidencia: casos/20261208T210640Z_C07_diagnosticar.txt

## 9-
V1: 5227 lecturas por búsqueda y p95 de 71.4 ms.
V2: 95 lecturas por búsqueda y p95 de 1 ms.

EXPLAIN PLAN no ejecuta ni conoce el tipo de la variable, así que predijo el índice.

Evidencia: casos/20261208T210626Z_C07_entender.txt, casos/20261208T210921Z_C07_validar.txt

## 10-

En CLIENTE: antes 3 estimadas frente a 56 reales; después 50 frente a 56. Se separan por primera vez en la línea Id 3 (TABLE ACCESS de CLIENTE, filtro COMUNIDAD).

Evidencia: casos/20261208T211002Z_C08_diagnosticar.txt, casos/20261208T211027Z_C08_solucionar.txt

## 11-

Porque supone que las columnas son independientes, y no lo son: cada ciudad pertenece a una sola comunidad.

Evidencia: casos/20261208T210952Z_C08_entender.txt

## 12-
Filas: 100 según las estadísticas frente a 200 100 reales.
Antes: NESTED LOOPS y 212 290 lecturas.
Después: HASH JOIN y 5907 lecturas.

Evidencia: casos/20261208T212758Z_C12_entender.txt, casos/20261208T212907Z_C12_validar.txt

## 13-

La tarea automática solo recoge en la ventana nocturna (22:00) y el informe se ejecutó antes. Debe recoger el propio proceso de carga, justo al terminar.

Evidencia: casos/20261208T212914Z_C12_observar.txt

## 14-
Pendientes: PUBLISH = FALSE y recoger. Se comprueba en DBA_TAB_PENDING_STATS.
Probar: optimizer_use_pending_statistics = TRUE en la sesión. Se comprueba en PLAN_TABLE (185 277 filas).
Publicar: PUBLISH_PENDING_STATS. Se comprueba en DBA_TAB_STATISTICS (STALE = NO).
Restaurar: RESTORE_TABLE_STATS. Se comprueba en DBA_TAB_STATS_HISTORY y DBA_TAB_COL_STATISTICS.
Bloquear: LOCK_TABLE_STATS. Se comprueba en DBA_TAB_STATISTICS (STATTYPE_LOCKED = ALL).

Evidencia: casos/20261208T213008Z_C13_solucionar.txt, casos/20261208T213034Z_C13_observar.txt

## 15-

ORA-20005: object statistics are locked. Se recoge con force => TRUE, o desbloqueando con UNLOCK_TABLE_STATS.

Evidencia: casos/20261208T213034Z_C13_observar.txt

## 16-
Antes: 5266 lecturas por apertura.
Después: 118 lecturas por apertura.

Lo probé creando el índice INVISIBLE y activando optimizer_use_invisible_indexes = TRUE solo en mi sesión.

Evidencia: casos/20261208T213115Z_C14_solucionar.txt, casos/20261208T213128Z_C14_validar.txt

## 17-

Redo: 9007 KB sin índice, 10 403 KB con el índice INVISIBLE y 10 403 KB con el índice VISIBLE. Demuestra que un índice invisible se mantiene igual en cada DML.

Evidencia: casos/20261208T213151Z_C14_observar.txt

## 18-
SLI: latencia p95 de la búsqueda.
SLO: p95 < 20 ms.
p95: 153.9 ms antes y 0.71 ms después.
Instantáneas AWR: 45 y 46.

Evidencia: casos/20261208T213547Z_C17_entender.txt, casos/20261208T214401Z_C17_validar.txt

## 19-
ASH: SQL 0dbx7196jdajy, en CPU.
AWR: ese SQL era el que más tiempo consumía (5253 lecturas por ejecución).
ADDM: recomendaba el SQL Tuning Advisor.

Ninguna podía decir la causa (la conversión TO_NUMBER). El único cambio fue usar BUSCAR_CP_V2, con un parámetro VARCHAR2.

Evidencia: casos/20261208T213557Z_C17_diagnosticar.txt, casos/20261208T214140Z_C17_solucionar.txt

## 20-
Lunes: plan 1767728868, 194 lecturas.
Martes: plan 2571571058, 5227 lecturas.
Con la línea base: plan 1767728868, 189 lecturas.

Evidencia: casos/20261208T214551Z_C18_provocar.txt, casos/20261208T214728Z_C18_validar.txt

## 21-

La evolución lo rechazó porque rendía peor que el plan de la línea base, y quedó como no aceptado. Queda pendiente corregir la preferencia METHOD_OPT (SIZE 1) para que no se pierda el histograma de ESTADO.

Evidencia: casos/20261208T214736Z_C18_observar.txt

## 22-

El cambio de tipo de dato del C17: p95 de 153.9 ms a 0.71 ms y mejora ×254.7. Fue un solo cambio en la aplicación, sin objetos nuevos y sin afectar a otras sentencias.

Evidencia: herramientas/20261208T214400Z_t6-base.txt