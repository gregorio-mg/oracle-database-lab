He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E046

## Entrada 1
- **Herramienta:** Gemini (asistente de IA en sesión de laboratorio)
- **Prompt (literal, copiado tal cual):**
```text
En C18 validar me sale: FALLO Lecturas por ejecución con SPM: 5225 frente a 4968 del plan del martes, porque ESTADO tiene 118K filas en 'P'. ¿Cómo restauro la distribución original de T6.PEDIDO.ESTADO antes de repetir C18?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
UPDATE t6.pedido SET estado = CASE WHEN id_pedido <= 20000 THEN 'P' ELSE 'C' END;
COMMIT;
ALTER INDEX t6.ix_t6_ped_estado REBUILD;
```
- **Dónde lo usé (parte, script o pregunta):** Parte F · Caso `C18` (preparación de distribución asimétrica en `T6.PEDIDO.ESTADO` antes de repetir las 6 fases de `caso C18`).
- **Propósito (para qué lo necesitaba):** Restaurar la selectividad original de `estado = 'P'` (20.000 filas frente a 1.000.000) alterada tras casos previos para validar correctamente la línea base SPM frente al recorrido completo.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Cambia al contenedor `FREEPDB1`, asigna 'P' a los primeros 20.000 pedidos y 'C' al resto, confirma la transacción y reconstruye el índice `IX_T6_PED_ESTADO` para eliminar bloques vacíos tras la actualización masiva.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/casos/20261206T234433Z_C18_validar.txt`

## Entrada 2
- **Herramienta:** Gemini (asistente de IA en sesión de laboratorio)
- **Prompt (literal, copiado tal cual):**
```text
He ejecutado incidente INC-605 romper e incidente INC-605 pistas: las estadísticas de T6.CESTA están en 100 filas con STALE = YES y LOCKED = ALL tras insertar 196.000 filas. ¿Qué comandos exactos aplico para resolverlo siguiendo RB-2?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
EXEC DBMS_STATS.UNLOCK_TABLE_STATS('T6', 'CESTA');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'FALSE');
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CESTA', method_opt => 'FOR ALL COLUMNS SIZE 1');
ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
ALTER SESSION SET optimizer_adaptive_plans = FALSE;
DELETE FROM plan_table;
EXPLAIN PLAN FOR SELECT COUNT(*), SUM(p.importe) FROM t6.cesta k JOIN t6.pedido p ON p.id_pedido = k.id_pedido;
SELECT id, operation, options, object_name, cardinality FROM plan_table ORDER BY id;
ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'CESTA');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CESTA', 'PUBLISH', 'TRUE');
```
- **Dónde lo usé (parte, script o pregunta):** Parte G · Incidente 1 (`INC-605`).
- **Propósito (para qué lo necesitaba):** Desbloquear las estadísticas de `T6.CESTA`, recogerlas en modo pendiente (`PUBLISH = FALSE`), verificar el cambio de plan a `HASH JOIN` en sesión aislada y publicarlas de forma segura según el runbook RB-2.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Desbloquea `T6.CESTA` con `UNLOCK_TABLE_STATS`, activa la recogida pendiente con `SET_TABLE_PREFS`, recoge estadísticas reales de las 196.100 filas, comprueba en sesión con `optimizer_use_pending_statistics = TRUE` que el plan elige `HASH JOIN` y finalmente publica las estadísticas y restaura `PUBLISH = TRUE`.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261206T235006Z_INC-605_verificar.txt`

## Entrada 3
- **Herramienta:** Gemini (asistente de IA en sesión de laboratorio)
- **Prompt (literal, copiado tal cual):**
```text
En INC-610, PDB_SPFILE$ muestra optimizer_index_cost_adj = 2200 en FREEPDB1. ¿Cómo lo devuelvo a su valor por defecto tanto en memoria como en el SPFILE de la PDB?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH;
ALTER SYSTEM FLUSH SHARED_POOL;
```
- **Dónde lo usé (parte, script o pregunta):** Parte G · Incidente 2 (`INC-610`).
- **Propósito (para qué lo necesitaba):** Restablecer al valor por defecto (`100`) el parámetro `optimizer_index_cost_adj = 2200` guardado en el SPFILE de `FREEPDB1` e invalidar los cursores degradados.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Selecciona la PDB `FREEPDB1`, elimina la personalización de `optimizer_index_cost_adj` tanto en memoria como en `PDB_SPFILE$` mediante `ALTER SYSTEM RESET ... SCOPE=BOTH` y limpia la Shared Pool para recompilar los planes usando índices.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261206T235645Z_INC-610_verificar.txt`

## Entrada 4
- **Herramienta:** Gemini (asistente de IA en sesión de laboratorio)
- **Prompt (literal, copiado tal cual):**
```text
En INC-611, t6 estad CLIENTE muestra que no hay extensiones sobre (CIUDAD, COMUNIDAD). ¿Cómo creo la extensión y recojo sus estadísticas en modo pendiente antes de publicar?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
DECLARE
  v_ext VARCHAR2(128);
BEGIN
  v_ext := DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(ciudad, comunidad)');
END;
/
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CLIENTE', 'PUBLISH', 'FALSE');
EXEC DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', method_opt => 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS (ciudad, comunidad) SIZE 254');
EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6', 'CLIENTE');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'CLIENTE', 'PUBLISH', 'TRUE');
```
- **Dónde lo usé (parte, script o pregunta):** Parte G · Incidente 3 (`INC-611`).
- **Propósito (para qué lo necesitaba):** Crear estadísticas extendidas de grupo de columnas sobre `(ciudad, comunidad)` en `T6.CLIENTE` y publicarlas de forma segura para corregir la subestimación de cardinalidad.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Registra la extensión `(ciudad, comunidad)` con `DBMS_STATS.CREATE_EXTENDED_STATS`, recoge las estadísticas de la extensión con histograma en modo pendiente (`PUBLISH = FALSE`) y las publica con `PUBLISH_PENDING_STATS` para que el optimizador estime las 50 filas reales de `Ciudad0738 / COM08`.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261206T235811Z_INC-611_verificar.txt`
