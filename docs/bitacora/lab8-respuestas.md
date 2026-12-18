# Laboratorio 8 · Respuestas · E046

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
   - [Completar con SID,SERIAL#, STATUS, segundos y evento de tu evidencia de C01 en `docs/bitacora/lab8/evidencia/casos/`]
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?
   - Subir el aislamiento no suelta los bloqueos de fila que retiene una sesión `INACTIVE`, y reiniciar la base tira abajo a todos los usuarios sin necesidad. `MAX_IDLE_BLOCKER_TIME` corta de forma automática cualquier sesión inactiva que pase demasiado tiempo bloqueando a otras.

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
   - [Pegar las dos filas del deadlock graph de tu evidencia de C02 en `docs/bitacora/lab8/evidencia/casos/`]
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?
   - Oracle deshace solo la sentencia que cierra el ciclo, no toda la transacción, y devuelve `ORA-00060` a esa sesión. Si todos bloquean las filas en el mismo orden (por ejemplo, `id_cuenta` ascendente), no llega a formarse la espera circular.

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
   - [Completar con evento, REQUEST y objeto de tu evidencia de C03 en `docs/bitacora/lab8/evidencia/casos/`]
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?
   - [Completar con tiempos antes/después de tu evidencia de C03.] Se lanzó con `ONLINE` para no bloquear las escrituras concurrentes en `MOVIMIENTO` mientras se crea el índice.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
   - [Completar con saldo esperado/obtenido de tu evidencia de C04.] Las dos sesiones leen el mismo saldo inicial, calculan por su lado y la segunda escritura pisa a la primera.
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.
   - Con `SELECT ... FOR UPDATE` bloqueas la fila desde el inicio y evitas la pérdida, a costa de más espera si hay concurrencia. El `UPDATE` atómico (`SET saldo = saldo + ...`) es rápido y directo, aunque no sirve cuando hay lógica compleja en medio. El control optimista con versión ahorra bloqueos largos, pero te obliga a reintentar cuando choca otra sesión.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
   - [Completar con SID, MODULE/ACTION, LOCKED_MODE y DDL_LOCK_TIMEOUT de tu evidencia de C09.]
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?
   - [Completar con las filas y segundos de tu evidencia de C09.] `NOWAIT` devuelve `ORA-00054` al instante. `WAIT n` aguarda hasta `n` segundos antes de rendirse. `SKIP LOCKED` ignora las filas ocupadas y sigue con las libres.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?
   - [Completar con saldos antes/después de tu evidencia de C13.] `ROLLBACK TO SAVEPOINT` deshace solo lo posterior a ese punto y mantiene el resto. La transacción sigue abierta porque ni confirma (`COMMIT`) ni la cancela entera (`ROLLBACK`).
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?
   - [Completar con modo TM de tu evidencia de C13.] `SHARE NOWAIT` choca con bloqueos de fila (`TX`/`TM RX`), mientras que `ROW SHARE` permite convivir con DML en otras filas.

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
   - [Completar con las diferencias de tu evidencia de C14.] En `READ COMMITTED` cada sentencia lee la foto confirmada en su propio instante. Si otra sesión hace `COMMIT` entre dos consultas, los totales dejan de cuadrar.
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?
   - [Completar con el código de error ORA de tu evidencia de C14.] Cuanto más dura una transacción `READ ONLY`, más tiempo hay que conservar versiones antiguas en el undo y más fácil es tropezar con `ORA-01555: snapshot too old`.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
   - [Completar con valores exactos de tu evidencia de C05.]
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?
   - El informe largo se lleva el error, pero lo causan otras sesiones que sobrescriben el undo que aún necesitaba leer. `RETENTION GUARANTEE` protege ese undo no expirado; si el tablespace se llena, las escrituras fallan con `ORA-30036`.

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
   - La carga masiva pedía unos `44.1 MB` de undo [completar bloques `USED_UBLK` y tamaño exacto de tu evidencia de C06].
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?
   - Se rompe la atomicidad: si el proceso cae a mitad, la tabla queda actualizada a medias. Solo compensa hacerlo si la carga es idempotente o se puede reanudar sin dejar datos incoherentes.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
   - [Completar con valores de cuentas 1 y 2 y líneas del alert log de tu evidencia de C12.] Sobrevive la cuenta que hizo `COMMIT` antes de la caída y se pierde la que se quedó sin confirmar.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?
   - El *roll forward* vuelve a aplicar desde el redo todo lo registrado antes del corte, esté confirmado o no. Después, el *rollback* deshace con el undo lo que quedó abierto. No hizo falta restaurar backup porque tanto los datafiles como los redo logs seguían intactos.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
   - [Completar con SCN y conteo de filas de tu evidencia de C15.] Se recuperan mientras esas imágenes anteriores sigan vivas en el undo, según `UNDO_RETENTION` y el espacio disponible.
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?
   - [Completar con valores de redo y estados de segmentos de tu evidencia de C15.] Con `TEMP_UNDO_ENABLED = TRUE`, el undo de las tablas temporales se va al tablespace temporal y baja el redo generado.

## Parte D · Incidente 1 · INC-803
- **Síntoma (con números):** La baja de la cuenta `10146` se quedó colgada esperando `17` segundos (`docs/bitacora/lab8/evidencia/incidentes/20261218T224838Z_INC-803_romper.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** Lancé `t8 bloqueos` para sacar el árbol de espera. El bloqueador raíz era `63,18419` (`U8`, `INC-803`, `cafeteria`, `INACTIVE`, `19` s en `SQL*Net message from client`). La sesión parada era `229,49693` (`U8`, `INC-803`, `bajas`, `ACTIVE`, `17` s en `enq: TX - row lock contention` sobre `MOVIMIENTO`).
- **Causa raíz:** La clave ajena `MOVIMIENTO.ID_CUENTA` no tenía índice. Al borrar en `CUENTA`, Oracle bloqueó la tabla hija y chocó con la transacción abierta de `cafeteria`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Maté las dos sesiones con `ALTER SYSTEM KILL SESSION '63,18419' IMMEDIATE;` y `ALTER SYSTEM KILL SESSION '229,49693' IMMEDIATE;`. Después creé el índice con `CREATE INDEX u8.ix_mov_cuenta ON u8.movimiento (id_cuenta) ONLINE;` para cortar futuros bloqueos en la FK, y terminé ejecutando `DELETE FROM u8.cuenta WHERE id_cuenta = 10146; COMMIT;`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261218T224955Z_INC-803_verificar.txt` (4/4 OK).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Indexar por defecto toda clave ajena cuyas filas padre reciban `DELETE` o `UPDATE`. A cambio se ocupa más espacio en disco y cada DML sobre `MOVIMIENTO` tiene que mantener el índice.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** La carga masiva (`UPDATE movimiento SET relleno = REVERSE(relleno)` en una sola transacción) falló por falta de undo con `ORA-30036` (`docs/bitacora/lab8/evidencia/incidentes/20261218T225038Z_INC-805_romper.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** Revisé con `t8 undo` el parámetro `undo_tablespace` (`UNDO_L8`), el tamaño y la autoextensión. `UNDO_L8` estaba clavado en `10 MB` fijos (`AUT=NO`, `MAX_MB=0`, `NOGUARANTEE`).
- **Causa raíz:** `UNDO_L8` no tenía espacio suficiente ni margen para crecer. Con `10 MB` fijos es imposible absorber un `UPDATE` masivo que en `C06` ya rondaba los `44.1 MB`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Mediante un bloque PL/SQL sobre `dba_data_files`, amplié el datafile de `UNDO_L8` con `ALTER DATABASE DATAFILE '<ruta>' RESIZE 200M;` y activé `ALTER DATABASE DATAFILE '<ruta>' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;`. Así la carga entra holgada y el tablespace puede crecer con un tope controlado.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261218T225141Z_INC-805_verificar.txt` (3/3 OK).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Dejar el tablespace de undo con `AUTOEXTEND` acotado (`MAXSIZE`) y vigilar el consumo en cargas grandes. El coste es asumir hasta `2 GB` de disco si coinciden transacciones largas.

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
   - El caso C03 (FK sin índice) es el que más me recuerda a problemas reales. Un borrado en la tabla padre se queda colgado porque nadie indexó la clave ajena en la tabla hija y choca con transacciones abiertas. Ahora revisaría los índices de las FK antes de subir un esquema nuevo o lanzar una baja masiva. Si hace falta crearlo con la base en marcha, lo haría con `ONLINE` para no parar a los usuarios.
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
   - No realizado (opcional).
