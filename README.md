# PoC dbt & Snowflake | Credit Card Transactions
PoC colaborativa de dbt y Snowflake para la transformación, validación y análisis de movimientos de tarjetas de crédito.

---

## Objetivo

Construir un proyecto dbt completo sobre Snowflake, desde los datos en bruto hasta modelos listos para análisis. El proyecto cubre:

- Limpieza y tipado de datos (importes con `$`, `Yes/No`, fechas en texto…).
- Tests de calidad y de integridad entre tablas.
- **Carga incremental** con datos que llegan repetidos, corregidos o tarde.
- **Snapshots** para guardar el historial de cambios de las tarjetas.
- Documentación y lineage desde la app de dbt.

---

## Dataset

[Credit Card Transactions (IBM)](https://www.kaggle.com/datasets/ealtman2019/credit-card-transactions): datos sintéticos de clientes, tarjetas y movimientos. El original tiene unos 24 millones de transacciones. Para la PoC se usa una **muestra coherente de 100 usuarios** con todas sus tarjetas y todos sus movimientos, así las relaciones entre tablas no se rompen.

| Tabla | Filas | Contenido |
|---|---|---|
| `users` | 100 | Clientes: datos personales, ingresos, deuda, FICO… |
| `cards` | 300 | Tarjetas de cada cliente: marca, tipo, límite de crédito… |
| `transactions` | 1.228.058 | Movimientos de 1994 a 2020: importe, comercio, MCC, fraude… |

Los ficheros a cargar y el orden de carga están en [`datasets/incremental/`](datasets/incremental/README.md).

---

## Modelo entidad-relación

Cada **usuario** tiene varias **tarjetas** y cada tarjeta tiene muchas **transacciones**. Cada transacción pertenece a una **categoría de comercio** (MCC).

```mermaid
erDiagram
    dim_users_cleansed ||--o{ dim_cards_cleansed : "tiene"
    dim_cards_cleansed ||--o{ fct_transactions : "realiza"
    seed_mcc_codes ||--o{ fct_transactions : "clasifica"

    dim_users_cleansed {
        int user_id PK
        string person_name
        string gender
        int birth_year
        string city
        string state
        number yearly_income
        number total_debt
        int fico_score
        int num_credit_cards
    }

    dim_cards_cleansed {
        string card_id PK "user_id + card_index"
        int user_id FK
        int card_index
        string card_brand
        string card_type
        date expires_on
        boolean has_chip
        number credit_limit
        date acct_open_date
        boolean card_on_dark_web
    }

    fct_transactions {
        int transaction_id PK
        string card_id FK
        int user_id FK
        timestamp transaction_at
        number amount
        string transaction_type
        string merchant_id
        string merchant_city
        string merchant_state
        int mcc FK
        string errors
        boolean is_fraud
        timestamp _loaded_at
    }

    seed_mcc_codes {
        int mcc PK
        string description
    }
```

**Claves:**
- `users` no trae id en el original: `user_id` es la posición de la fila (0–1999).
- En el original, una tarjeta se identifica por `user_id` + `card_index`. En la capa silver se crea `card_id` uniendo ambos.
- `transaction_id` no existe en el original. Se generó al preparar los datos y es **fijo**: la misma transacción tiene siempre el mismo id. Es la clave del incremental.
- `card_number` y `cvv` **no pasan** de la capa raw (gobierno del dato).

---

## Arquitectura por capas

| Capa | Prefijo | Dónde | Qué hace | Materialización |
|---|---|---|---|---|
| **Raw** | `raw_` | Snowflake (`RAW`) | Datos tal cual llegan de los ficheros, todo texto | Tablas (`COPY INTO`) |
| **Bronze** | `src_` | dbt | Renombrar columnas y poco más, 1 a 1 con raw | `view` |
| **Silver** | `dim_` · `fct_` · `scd_` | dbt | Limpieza, tipado, deduplicación, carga incremental e historial | `table` · `incremental` · `snapshot` |
| **Gold** | `mart_` | dbt | Modelos de negocio listos para análisis o BI | `table` |
| — | `seed_` | dbt | Tablas pequeñas de referencia en el repo | `seed` |

### Lineage

```mermaid
flowchart LR
    raw_users --> src_users --> dim_users_cleansed
    raw_cards --> src_cards --> dim_cards_cleansed
    raw_cards -.-> scd_raw_cards
    raw_transactions --> src_transactions --> fct_transactions

    dim_users_cleansed --> dim_cards_w_users
    dim_cards_cleansed --> dim_cards_w_users

    fct_transactions --> mart_monthly_spend
    dim_cards_w_users --> mart_monthly_spend
    fct_transactions --> mart_fraud_summary
    dim_cards_w_users --> mart_fraud_summary
    fct_transactions --> mart_card_utilization
    dim_cards_w_users --> mart_card_utilization
    fct_transactions --> mart_spend_by_category
    seed_mcc_codes --> mart_spend_by_category

    classDef raw fill:#e5e7eb,stroke:#e5e7eb,color:#1f2937
    classDef src fill:#cfe8ee,stroke:#cfe8ee,color:#1f2937
    classDef core fill:#9fd0d8,stroke:#9fd0d8,color:#1f2937
    classDef mart fill:#0b5563,stroke:#0b5563,color:#ffffff
    classDef seed fill:#fde68a,stroke:#fde68a,color:#78350f

    class raw_users,raw_cards,raw_transactions raw
    class src_users,src_cards,src_transactions src
    class dim_users_cleansed,dim_cards_cleansed,fct_transactions,dim_cards_w_users,scd_raw_cards core
    class mart_monthly_spend,mart_fraud_summary,mart_card_utilization,mart_spend_by_category mart
    class seed_mcc_codes seed
```

| Modelo | Capa | Descripción |
|---|---|---|
| `src_users` · `src_cards` · `src_transactions` | Bronze | Renombran columnas a `snake_case` |
| `dim_users_cleansed` | Silver | Usuarios con importes y números ya tipados |
| `dim_cards_cleansed` | Silver | Tarjetas tipadas, sin número ni CVV |
| `scd_raw_cards` | Silver | Snapshot: historial de cambios de cada tarjeta (SCD tipo 2) |
| `fct_transactions` | Silver | Movimientos limpios. **Incremental** con `merge` sobre `transaction_id` |
| `dim_cards_w_users` | Silver | Tarjetas con los datos de su titular |
| `mart_monthly_spend` | Gold | Gasto mensual por cliente y tarjeta |
| `mart_fraud_summary` | Gold | Fraude por tipo de transacción, estado, tarjeta en la dark web… |
| `mart_card_utilization` | Gold | Gasto frente al límite de crédito de cada tarjeta |
| `mart_spend_by_category` | Gold | Gasto por categoría de comercio (MCC) |
| `seed_mcc_codes` | Seed | Descripción de cada código MCC |

> La línea discontinua indica que el snapshot `scd_raw_cards` lee directamente de raw, como se hace en el curso.

---

## Organización del trabajo

Cada persona lleva una rama y todo entra en `main` mediante pull request con **al menos una revisión**. Así todos vemos lo que hacen los demás.

| Rama | Responsable | Alcance |
|---|---|---|
| `feature/staging` | Persona 2 | Capa bronze: sources y modelos `src_` |
| `feature/modelos-analiticos` | Persona 3 | Capas silver y gold: `dim_`, `fct_`, `mart_` |
| `feature/incremental` | Persona 4 | Carga incremental de `fct_transactions` y snapshot de tarjetas |
| `feature/calidad-datos` | Persona 1 | Tests genéricos y singulares, y documentación de los problemas encontrados |

---

## Estructura del repositorio

```
├── datasets/incremental/   Ficheros a cargar en Snowflake y resultados esperados
├── models/                 Modelos dbt (src, dim, fct, mart)
├── snapshots/              Snapshots (scd_)
├── seeds/                  Tablas de referencia (seed_)
├── tests/                  Tests singulares
├── macros/                 Macros (p. ej., carga de ficheros)
└── analyses/               Consultas de análisis
```
