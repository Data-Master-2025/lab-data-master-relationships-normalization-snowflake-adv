![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Lab Avanzado | Normalización Avanzada, Integridad Referencial y Modelado Dimensional para SEAT

## Objetivo

Aplicar técnicas avanzadas de normalización (hasta 5FN/BCNF), implementar integridad referencial compleja, y diseñar modelos híbridos (normalizado + dimensional) para el servicio postventa de SEAT. Este lab requiere conocimientos profundos de teoría de bases de datos y capacidad de análisis de dependencias funcionales.

## Requisitos

* Conocimientos previos: Normalización básica (1FN-3FN), integridad referencial, dependencias funcionales.

## Entrega

- Prepara todos los archivos solicitados en la sección "Entregables"
- Sube tu solución al campus en el campo de entrega correspondiente

## 📊 Escenario SEAT

Eres el arquitecto de datos senior responsable de diseñar un modelo de datos altamente normalizado para el servicio postventa de SEAT. El modelo debe:

- **Cumplir hasta 5FN/BCNF**: Eliminar todas las dependencias anómalas
- **Mantener integridad referencial**: Aunque Snowflake no la aplique físicamente, implementarla lógicamente
- **Optimizar para operaciones**: Balancear normalización con rendimiento
- **Soportar análisis**: Diseñar vistas desnormalizadas para consultas frecuentes

## 🧪 Desafío 1 – Análisis de Dependencias Funcionales

### 1.1 Dataset Complejo de Servicio Postventa

Analiza el siguiente dataset que contiene información de visitas de servicio:

| ID_VISITA | FECHA | ID_VEHICULO | MODELO | COMBUSTIBLE | MATRICULA | KM | ID_TALLER | CIUDAD_TALLER | PAIS_TALLER | TIPO_SERVICIO | COSTE | ID_CLIENTE | NOMBRE_CLIENTE | PAIS_CLIENTE | SEGMENTO | ID_RECAMBIO | NOMBRE_RECAMBIO | CATEGORIA | PROVEEDOR | CANTIDAD | PRECIO_UNIT |
|-----------|-------|-------------|--------|-------------|-----------|----|-----------|---------------|-------------|---------------|-------|------------|----------------|--------------|----------|-------------|-----------------|-----------|-----------|----------|-------------|
| V001 | 2024-01-15 | VH001 | LEON | GASOLINA | 1234ABC | 45000 | T001 | Barcelona | ESP | REPARACION | 350.50 | C001 | Juan Pérez | ESP | VIP | P001 | Filtro aceite | Motor | PROV1 | 1 | 25.00 |
| V001 | 2024-01-15 | VH001 | LEON | GASOLINA | 1234ABC | 45000 | T001 | Barcelona | ESP | REPARACION | 350.50 | C001 | Juan Pérez | ESP | VIP | P002 | Pastillas freno | Frenos | PROV2 | 2 | 45.00 |
| V002 | 2024-02-20 | VH002 | IBIZA | DIESEL | 5678XYZ | 32000 | T002 | Madrid | ESP | MANTENIMIENTO | 180.00 | C002 | María García | ESP | REGULAR | P001 | Filtro aceite | Motor | PROV1 | 1 | 25.00 |

### 1.2 Identificar Dependencias Funcionales

En tu `lab-notes.md`, identifica todas las dependencias funcionales:

1. **Dependencias completas**: `ID_VISITA → FECHA, ID_VEHICULO, ID_TALLER, TIPO_SERVICIO, COSTE`
2. **Dependencias parciales**: `ID_VEHICULO → MODELO, COMBUSTIBLE, MATRICULA`
3. **Dependencias transitivas**: `ID_TALLER → CIUDAD_TALLER, PAIS_TALLER`
4. **Dependencias multivaluadas**: `ID_VISITA →→ ID_RECAMBIO` (un visita puede tener múltiples recambios)

> ✅ **Entregable**: Análisis completo de dependencias funcionales en `lab-notes.md`.

## 🏗️ Desafío 2 – Normalización hasta 5FN/BCNF

### 2.1 Aplicar 4FN (Cuarta Forma Normal)

La 4FN elimina dependencias multivaluadas. Crea tablas separadas:

```sql
CREATE DATABASE IF NOT EXISTS DEV_SILVER_DB;
USE DATABASE DEV_SILVER_DB;

CREATE SCHEMA IF NOT EXISTS S_SERVICE_POSTSALE;
USE SCHEMA S_SERVICE_POSTSALE;

-- Tabla de Visitas (sin dependencias multivaluadas)
CREATE OR REPLACE TABLE TB_SERVICE_VISIT (
    ID_VISIT VARCHAR(50) PRIMARY KEY,
    ID_VEHICLE NUMBER NOT NULL,
    ID_WORKSHOP VARCHAR(50) NOT NULL,
    ID_CUSTOMER NUMBER NOT NULL,
    DTE_VISIT DATE NOT NULL,
    CAT_SERVICE_TYPE VARCHAR(50) NOT NULL,
    QTY_KM_VEHICLE NUMBER,
    AMT_TOTAL_COST DECIMAL(10,2),
    AMT_LABOR_COST DECIMAL(10,2),
    RAT_SATISFACTION NUMBER(3,2),
    FLG_RECOMMENDATION BOOLEAN,
    AUD_TST_CREATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
)
COMMENT = 'Visitas de servicio - 4FN: sin dependencias multivaluadas';

-- Tabla de relación: Recambios por visita (separada para 4FN)
CREATE OR REPLACE TABLE TB_VISIT_PART (
    ID_VISIT VARCHAR(50) NOT NULL,
    ID_PART VARCHAR(50) NOT NULL,
    QTY_USED NUMBER NOT NULL,
    AMT_UNIT_PRICE DECIMAL(10,2),
    AMT_LINE_TOTAL DECIMAL(10,2) GENERATED ALWAYS AS (QTY_USED * AMT_UNIT_PRICE) STORED,
    PRIMARY KEY (ID_VISIT, ID_PART)
)
COMMENT = 'Recambios utilizados en visitas - 4FN: tabla separada para dependencia multivaluada';
```

### 2.2 Aplicar 5FN (Quinta Forma Normal)

La 5FN elimina dependencias de unión (join dependencies). Si una relación puede ser reconstruida por múltiples uniones, debe descomponerse:

```sql
-- Ejemplo: Si tenemos una relación ternaria que puede descomponerse
-- Tabla original (hipotética): TB_VISIT_PART_WORKSHOP
-- Puede descomponerse en:
-- - TB_VISIT_PART (visita ↔ recambio)
-- - TB_VISIT_WORKSHOP (visita ↔ taller) - ya existe en TB_SERVICE_VISIT
-- - TB_PART_WORKSHOP (recambio ↔ taller) - si un taller solo puede usar ciertos recambios

-- Tabla de relación: Recambios disponibles por taller (5FN)
CREATE OR REPLACE TABLE TB_WORKSHOP_PART (
    ID_WORKSHOP VARCHAR(50) NOT NULL,
    ID_PART VARCHAR(50) NOT NULL,
    FLG_AVAILABLE BOOLEAN DEFAULT TRUE,
    AMT_STOCK_PRICE DECIMAL(10,2),
    PRIMARY KEY (ID_WORKSHOP, ID_PART)
)
COMMENT = 'Recambios disponibles por taller - 5FN: descomposición de dependencia de unión';
```

### 2.3 Aplicar BCNF (Boyce-Codd Normal Form)

BCNF es más estricta que 3FN. Asegura que toda dependencia funcional no trivial tenga una superclave como determinante:

```sql
-- Ejemplo: Si MODELO → COMBUSTIBLE (un modelo siempre usa el mismo combustible)
-- Entonces MODELO debe ser clave o parte de una clave

-- Tabla de Modelos (BCNF)
CREATE OR REPLACE TABLE TB_MODEL (
    ID_MODEL VARCHAR(50) PRIMARY KEY,
    NAM_MODEL VARCHAR(100) NOT NULL,
    TYP_FUEL_TYPE VARCHAR(20) NOT NULL,  -- Determinado por modelo
    CAT_BRAND VARCHAR(50) DEFAULT 'SEAT',
    TYP_VEHICLE_TYPE VARCHAR(50),
    AUD_TST_CREATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
)
COMMENT = 'Modelos de vehículos - BCNF: MODELO determina COMBUSTIBLE';

-- Tabla de Vehículos (referencia a modelo)
CREATE OR REPLACE TABLE TB_VEHICLE (
    ID_VEHICLE NUMBER PRIMARY KEY,
    ID_MODEL VARCHAR(50) NOT NULL,  -- FK a TB_MODEL
    REF_LICENSE_PLATE VARCHAR(20) UNIQUE,
    QTY_INITIAL_KM NUMBER,
    DTE_REGISTRATION DATE,
    ID_CURRENT_OWNER NUMBER,
    CAT_VEHICLE_STATUS VARCHAR(20) DEFAULT 'ACTIVE',
    AUD_TST_CREATE TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
)
COMMENT = 'Vehículos - BCNF: no duplica COMBUSTIBLE, referencia a MODELO';
```

> ✅ **Entregable**: `01-normalization-advanced.sql` con modelo normalizado hasta 5FN/BCNF.

## 🔗 Desafío 3 – Integridad Referencial Avanzada

### 3.1 Implementar Integridad Lógica

Aunque Snowflake no aplica `FOREIGN KEY` físicamente, implementa validaciones lógicas mediante stored procedures:

```sql
-- Stored Procedure para validar integridad referencial
CREATE OR REPLACE PROCEDURE SP_VALIDATE_REFERENTIAL_INTEGRITY()
RETURNS VARIANT
LANGUAGE SQL
AS
$$
DECLARE
  v_errors ARRAY := [];
  v_error_count NUMBER := 0;
  v_result VARIANT;
BEGIN
  -- Validar: Vehículos deben tener modelo válido
  SELECT COUNT(*) INTO v_error_count
  FROM TB_VEHICLE V
  WHERE NOT EXISTS (
    SELECT 1 FROM TB_MODEL M WHERE M.ID_MODEL = V.ID_MODEL
  );
  
  IF v_error_count > 0 THEN
    v_errors := ARRAY_APPEND(v_errors, OBJECT_CONSTRUCT(
      'rule', 'VEHICLE_MODEL_FK',
      'errors', v_error_count,
      'message', 'Vehículos con modelo inexistente'
    ));
  END IF;
  
  -- Validar: Visitas deben tener vehículo válido
  SELECT COUNT(*) INTO v_error_count
  FROM TB_SERVICE_VISIT V
  WHERE NOT EXISTS (
    SELECT 1 FROM TB_VEHICLE VE WHERE VE.ID_VEHICLE = V.ID_VEHICLE
  );
  
  IF v_error_count > 0 THEN
    v_errors := ARRAY_APPEND(v_errors, OBJECT_CONSTRUCT(
      'rule', 'VISIT_VEHICLE_FK',
      'errors', v_error_count,
      'message', 'Visitas con vehículo inexistente'
    ));
  END IF;
  
  -- Validar: Recambios en visitas deben existir
  SELECT COUNT(*) INTO v_error_count
  FROM TB_VISIT_PART VP
  WHERE NOT EXISTS (
    SELECT 1 FROM TB_PART P WHERE P.ID_PART = VP.ID_PART
  );
  
  IF v_error_count > 0 THEN
    v_errors := ARRAY_APPEND(v_errors, OBJECT_CONSTRUCT(
      'rule', 'VISIT_PART_PART_FK',
      'errors', v_error_count,
      'message', 'Recambios en visitas que no existen en catálogo'
    ));
  END IF;
  
  -- Retornar resultado
  SELECT OBJECT_CONSTRUCT(
    'status', CASE WHEN ARRAY_SIZE(v_errors) = 0 THEN 'PASS' ELSE 'FAIL' END,
    'total_errors', ARRAY_SIZE(v_errors),
    'errors', v_errors
  )
  INTO v_result;
  
  RETURN v_result;
END;
$$;
```

### 3.2 Triggers Lógicos para Mantener Integridad

Implementa lógica que prevenga violaciones de integridad:

```sql
-- Stored Procedure para insertar visita con validaciones
CREATE OR REPLACE PROCEDURE SP_INSERT_SERVICE_VISIT(
    P_ID_VISIT VARCHAR,
    P_ID_VEHICLE NUMBER,
    P_ID_WORKSHOP VARCHAR,
    P_DTE_VISIT DATE,
    P_CAT_SERVICE_TYPE VARCHAR,
    P_AMT_TOTAL_COST DECIMAL
)
RETURNS STRING
LANGUAGE SQL
AS
$$
BEGIN
  -- Validar que el vehículo existe
  IF NOT EXISTS (SELECT 1 FROM TB_VEHICLE WHERE ID_VEHICLE = P_ID_VEHICLE) THEN
    RETURN 'ERROR: Vehículo no existe';
  END IF;
  
  -- Validar que el taller existe
  IF NOT EXISTS (SELECT 1 FROM TB_WORKSHOP WHERE ID_WORKSHOP = P_ID_WORKSHOP) THEN
    RETURN 'ERROR: Taller no existe';
  END IF;
  
  -- Insertar si pasa validaciones
  INSERT INTO TB_SERVICE_VISIT (
    ID_VISIT, ID_VEHICLE, ID_WORKSHOP, DTE_VISIT, 
    CAT_SERVICE_TYPE, AMT_TOTAL_COST
  )
  VALUES (
    P_ID_VISIT, P_ID_VEHICLE, P_ID_WORKSHOP, P_DTE_VISIT,
    P_CAT_SERVICE_TYPE, P_AMT_TOTAL_COST
  );
  
  RETURN 'SUCCESS: Visita insertada correctamente';
END;
$$;
```

> ✅ **Entregable**: `02-referential-integrity.sql` con validaciones de integridad.

## 📊 Desafío 4 – Modelo Híbrido: Normalizado + Dimensional

### 4.1 Vistas Desnormalizadas para Análisis

Crea vistas que desnormalicen el modelo para consultas analíticas frecuentes:

```sql
-- Vista desnormalizada para análisis rápido
CREATE OR REPLACE VIEW V_SERVICE_VISIT_DENORMALIZED AS
SELECT
    V.ID_VISIT,
    V.DTE_VISIT,
    -- Información de vehículo (desnormalizada)
    VE.ID_VEHICLE,
    M.NAM_MODEL,
    M.TYP_FUEL_TYPE,
    VE.REF_LICENSE_PLATE,
    VE.QTY_INITIAL_KM,
    -- Información de taller (desnormalizada)
    W.ID_WORKSHOP,
    W.NAM_WORKSHOP,
    W.NAM_CITY AS WORKSHOP_CITY,
    W.REF_COUNTRY_CODE AS WORKSHOP_COUNTRY,
    -- Información de cliente (desnormalizada)
    C.ID_CUSTOMER,
    C.NAM_CUSTOMER,
    C.REF_COUNTRY_CODE AS CUSTOMER_COUNTRY,
    C.CAT_SEGMENT,
    -- Hechos de la visita
    V.CAT_SERVICE_TYPE,
    V.QTY_KM_VEHICLE,
    V.AMT_TOTAL_COST,
    V.AMT_LABOR_COST,
    V.RAT_SATISFACTION,
    V.FLG_RECOMMENDATION,
    -- Agregación de recambios
    COALESCE(VP.QTY_PARTS_TOTAL, 0) AS QTY_PARTS_USED,
    COALESCE(VP.AMT_PARTS_TOTAL, 0) AS AMT_PARTS_COST
FROM TB_SERVICE_VISIT V
JOIN TB_VEHICLE VE ON V.ID_VEHICLE = VE.ID_VEHICLE
JOIN TB_MODEL M ON VE.ID_MODEL = M.ID_MODEL
JOIN TB_WORKSHOP W ON V.ID_WORKSHOP = W.ID_WORKSHOP
JOIN TB_CUSTOMER C ON V.ID_CUSTOMER = C.ID_CUSTOMER
LEFT JOIN (
    SELECT 
        ID_VISIT,
        SUM(QTY_USED) AS QTY_PARTS_TOTAL,
        SUM(AMT_LINE_TOTAL) AS AMT_PARTS_TOTAL
    FROM TB_VISIT_PART
    GROUP BY ID_VISIT
) VP ON V.ID_VISIT = VP.ID_VISIT;
```

> ✅ **Entregable**: `03-hybrid-model.sql` con vistas desnormalizadas.

## 🔄 Desafío 5 – ETL Completo con Validaciones

### 5.1 Stored Procedure de ETL con Validaciones

Crea un stored procedure que:

1. Valide dependencias funcionales
2. Aplique normalización
3. Valide integridad referencial
4. Genere reportes de calidad

```sql
CREATE OR REPLACE PROCEDURE SP_LOAD_SERVICE_DATA_FROM_BRONZE()
RETURNS VARIANT
LANGUAGE SQL
AS
$$
DECLARE
  v_batch_id VARCHAR(100) := 'BATCH_' || TO_CHAR(CURRENT_TIMESTAMP(), 'YYYYMMDDHH24MISS');
  v_result VARIANT;
  v_rows_processed NUMBER;
  v_rows_rejected NUMBER;
BEGIN
  -- Paso 1: Validar y cargar modelos únicos
  INSERT INTO TB_MODEL (ID_MODEL, NAM_MODEL, TYP_FUEL_TYPE)
  SELECT DISTINCT
    MODEL AS ID_MODEL,
    MODEL AS NAM_MODEL,
    FUEL_TYPE AS TYP_FUEL_TYPE
  FROM DEV_BRONZE_DB.B_SERVICE_SYSTEM.TB_VISITS_RAW
  WHERE MODEL IS NOT NULL AND FUEL_TYPE IS NOT NULL
  ON CONFLICT (ID_MODEL) DO NOTHING;
  
  -- Paso 2: Validar y cargar vehículos
  INSERT INTO TB_VEHICLE (ID_VEHICLE, ID_MODEL, REF_LICENSE_PLATE, QTY_INITIAL_KM)
  SELECT DISTINCT
    TRY_TO_NUMBER(VEHICLE_ID) AS ID_VEHICLE,
    MODEL AS ID_MODEL,
    LICENSE_PLATE AS REF_LICENSE_PLATE,
    TRY_TO_NUMBER(KM) AS QTY_INITIAL_KM
  FROM DEV_BRONZE_DB.B_SERVICE_SYSTEM.TB_VISITS_RAW
  WHERE TRY_TO_NUMBER(VEHICLE_ID) IS NOT NULL
    AND MODEL IS NOT NULL
    AND EXISTS (SELECT 1 FROM TB_MODEL M WHERE M.ID_MODEL = MODEL);
  
  GET DIAGNOSTICS v_rows_processed = ROW_COUNT;
  
  -- Paso 3: Validar integridad referencial
  CALL SP_VALIDATE_REFERENTIAL_INTEGRITY() INTO v_result;
  
  -- Retornar métricas
  SELECT OBJECT_CONSTRUCT(
    'batch_id', v_batch_id,
    'rows_processed', v_rows_processed,
    'referential_integrity', v_result,
    'status', 'SUCCESS'
  )
  INTO v_result;
  
  RETURN v_result;
END;
$$;
```

> ✅ **Entregable**: `04-etl-with-validations.sql` con ETL completo.

## Entregables

Asegúrate de incluir los siguientes archivos en tu entrega:

* `01-normalization-advanced.sql` – Modelo normalizado hasta 5FN/BCNF
* `02-referential-integrity.sql` – Validaciones de integridad referencial
* `03-hybrid-model.sql` – Vistas desnormalizadas para análisis
* `04-etl-with-validations.sql` – ETL completo con validaciones
* `lab-notes.md` – Documento completo que incluya:
  * Análisis de dependencias funcionales identificadas
  * Justificación de normalización hasta 5FN/BCNF
  * Estrategia de integridad referencial implementada
  * Trade-offs entre normalización y rendimiento
  * Decisiones de diseño y recomendaciones

## 🎉 Conclusión

Has aplicado técnicas avanzadas de normalización y diseñado un modelo robusto con integridad referencial para el servicio postventa de SEAT. Este modelo balancea normalización extrema con necesidades de análisis.

¡Excelente trabajo!

