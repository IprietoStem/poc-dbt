# Datos para la carga incremental

Ficheros para probar en la POC cómo se cargan los datos **poco a poco**, como en la vida real: primero el histórico y después lotes nuevos que traen filas nuevas, filas repetidas y filas corregidas.

Todo sale de la muestra de 100 usuarios del dataset de IBM. Los genera [`scripts/split_incremental.py`](../../scripts/split_incremental.py).

```
incremental/
├── load/          ← SE CARGAN en Snowflake, carpeta a carpeta y en orden
│   ├── 0_initial/
│   ├── 1_batch_01/
│   └── 2_batch_02/
└── expected/      ← NO se cargan: son las soluciones para comprobar
```

> ⚠️ Solo se carga lo de `load/`. Nada más. Al terminar los tres pasos, Snowflake tiene que tener las 1.228.058 transacciones de la muestra, ni una más ni una menos.

---

## Orden de carga

| Paso | Carpeta | Ficheros | Qué se hace |
|---|---|---|---|
| 1 | `load/0_initial/` | `users.csv.gz`<br>`cards_initial.csv.gz`<br>`transactions_initial.csv.gz` | Carga inicial. Luego `dbt build` y primer `dbt snapshot` |
| 2 | `load/1_batch_01/` | `transactions_batch_01.csv.gz`<br>`cards_batch_01.csv.gz` | Primer lote. Luego `dbt build` y `dbt snapshot` |
| 3 | `load/2_batch_02/` | `transactions_batch_02.csv.gz` | Segundo lote. Luego `dbt build` |

Después de cada paso, compara el resultado con [`expected/expected_summary.json`](expected/expected_summary.json) (ver [Comprobaciones](#comprobaciones)).

---

## Qué es cada fichero

### `load/0_initial/`: carga inicial

| Fichero | Filas | Contenido |
|---|---|---|
| `users.csv.gz` | 100 | Los usuarios. No cambian en ningún lote |
| `cards_initial.csv.gz` | 300 | Las tarjetas de esos usuarios, tal cual |
| `transactions_initial.csv.gz` | 1.103.692 | Todas las transacciones **hasta el 30/09/2018**, salvo unas pocas que llegan tarde en los lotes |

### `load/1_batch_01/`: primer lote

| Fichero | Filas | Contenido |
|---|---|---|
| `transactions_batch_01.csv.gz` | 94.374 | Transacciones del **01/10/2018 al 31/05/2019**, mezcladas con repetidas y corregidas (ver abajo) |
| `cards_batch_01.csv.gz` | 300 | Las **mismas** tarjetas, pero con 30 cambiadas. Es una foto completa: `raw.cards` se **vacía** y se recarga entera |

### `load/2_batch_02/`: segundo lote

| Fichero | Filas | Contenido |
|---|---|---|
| `transactions_batch_02.csv.gz` | 112.954 | Transacciones **desde el 01/06/2019 hasta el final** (feb. 2020), mezcladas igual que el lote 1 |

### `expected/`: soluciones (no se cargan)

| Fichero | Para qué sirve |
|---|---|
| `expected_summary.json` | Cuántas filas, cuántos fraudes y qué suma de importes debe haber después de cada paso. **La comprobación rápida** |
| `expected_changes.csv.gz` | Fila a fila: cada transacción repetida, corregida o que llega tarde, con su importe y fraude finales correctos |
| `expected_card_changes.csv` | Qué tarjeta cambia, qué dato y el valor viejo y nuevo |

---

## Qué traen los lotes: la regla 60/20/20

Cada lote de transacciones mezcla tres tipos de filas. De cada 100:

| % | Tipo | Qué debe pasar | Lote 1 | Lote 2 |
|---|---|---|---|---|
| 60 % | **Nuevas**: no estaban en la tabla | Se **añaden** | 56.609 | 67.757 |
| 20 % | **Repetidas sin cambios**: ya estaban y llegan igual | **No** se duplican | 18.870 | 22.586 |
| 20 % | **Corregidas**: ya estaban, pero con algo cambiado | Se **actualizan** | 18.870 | 22.586 |

Las corregidas son de dos tipos: **importe corregido** (la mayoría) o **fraude confirmado más tarde** (`Is Fraud?` pasa de `No` a `Yes`; 385 en el lote 1 y 466 en el lote 2).

### Además, dos trampas

- **Filas que llegan tarde:** algunas de las nuevas tienen fechas antiguas (1.136 en el lote 1 y 1.329 en el lote 2). Si el incremental filtra por la fecha de la transacción, **se pierden**.
- **Duplicados en el mismo fichero:** 25 transacciones por lote aparecen **dos veces**. La primera con un importe erróneo y la segunda con el bueno: **la última fila del fichero es la que vale**. Si no se deduplica, el `merge` de Snowflake da error.

### Tarjetas

`cards_batch_01.csv.gz` cambia 30 tarjetas: límite de crédito, `Card on Dark Web` (de `No` a `Yes`) o año del último cambio de PIN. Sirve para probar `dbt snapshot`: después de cargarlo, esas tarjetas deben tener **dos versiones**, la antigua con fecha de fin y la nueva vigente.

> dbt no controla estos casos por sí solo. La idea es detectarlos con tests, aplicar la solución en los modelos y documentar cada problema con su antes y después.

---

## Cómo cargar en Snowflake

Las tres carpetas de `load/` se suben al stage con la misma estructura (`@raw_stage/0_initial/`, etc.).

Los ficheros de transacciones tienen **16 columnas**: `transaction_id` y las 15 originales. `transaction_id` es **fijo**: la misma transacción tiene el mismo id en todos los ficheros, y es la clave para el `merge`.

Al cargar se añaden 3 columnas de control que **no vienen en el fichero**:

```sql
copy into raw.transactions from (
  select $1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,
         current_timestamp(),        -- _loaded_at: cuándo se cargó
         metadata$filename,          -- _file_name: de qué fichero viene
         metadata$file_row_number    -- _file_row_number: posición en el fichero
  from @raw_stage/1_batch_01/transactions_batch_01.csv.gz
);
```

- `_loaded_at`: el incremental filtra por esta columna, no por la fecha de la transacción.
- `_file_row_number`: con duplicados en el mismo fichero, se queda la fila con el número más alto.

---

## Comprobaciones

`fct_transactions` debe tener, después de cada paso:

| Después de | Filas | Fraudes | Suma de importes |
|---|---|---|---|
| Paso 1 (inicial) | 1.103.692 | 1.293 | 44.976.235,53 |
| Paso 2 (lote 1) | 1.160.301 | 1.790 | 47.234.734,64 |
| Paso 3 (lote 2) | 1.228.058 | 2.322 | 49.954.833,61 |

Si sale **más** filas, se están duplicando. Si salen **menos**, se están perdiendo (seguramente las que llegan tarde). Si las filas cuadran pero la suma o los fraudes no, no se están aplicando las correcciones.

---

## Regenerar los ficheros

Solo hace falta si se quieren cambiar fechas o porcentajes. Se necesita la muestra completa en `datasets/` (no está en el repo; pídesela a quien la generó):

```bash
py scripts/split_incremental.py --fraud-share 0.02
```

Con la misma semilla salen siempre los mismos ficheros. Los parámetros están explicados al principio del script.
