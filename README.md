# ✈️ Prueba Práctica Avanzada — Oracle SQL

## 👨‍🎓 Estudiante
**Nombre:** Sebastián Acaro  
**Curso:** 4to "B"  
**Asignatura:** Bases de Datos  
**Docente:** José Caiza  

---

# 📌 Escenario Asignado

## Aeropuerto Internacional — CASCADE

Entidades utilizadas:

- PASAJERO
- VUELO
- AEROLINEA
- BOLETO
- EQUIPAJE

La integridad referencial utilizada fue:

```sql
ON DELETE CASCADE
```

Esto permite que al eliminar un registro padre, se eliminen automáticamente los registros hijos relacionados.

---

# 📚 PARTE 1 — MODELADO Y DDL

## 🧩 Modelo lógico simplificado

```mermaid
erDiagram

    AEROLINEA {
        NUMBER ID_AER PK
        VARCHAR2 NOM_AER
        VARCHAR2 COD_IATA
        VARCHAR2 PAIS_ORI
    }

    PASAJERO {
        NUMBER ID_PAS PK
        VARCHAR2 NOM_PAS
        VARCHAR2 APE_PAS
        VARCHAR2 PASP_PAS
        VARCHAR2 NAC_PAS
    }

    VUELO {
        NUMBER ID_VUE PK
        VARCHAR2 COD_VUE
        VARCHAR2 ORI_VUE
        VARCHAR2 DES_VUE
        DATE FEC_SAL_VUE
        NUMBER ID_AER_PER FK
    }

    BOLETO {
        NUMBER ID_BOL PK
        NUMBER ID_PAS_PER FK
        NUMBER ID_VUE_PER FK
        VARCHAR2 ASI_BOL
        NUMBER PRE_BOL
    }

    EQUIPAJE {
        NUMBER ID_EQU PK
        NUMBER ID_BOL_PER FK
        NUMBER PES_BOL
        VARCHAR2 TIP_BOL
    }

    AEROLINEA ||--o{ VUELO : tiene
    PASAJERO ||--o{ BOLETO : compra
    VUELO ||--o{ BOLETO : genera
    BOLETO ||--o{ EQUIPAJE : contiene
```

---

# 🏗️ Explicación del modelo

Se diseñó una base de datos para representar el funcionamiento básico de un aeropuerto internacional.

## Relaciones implementadas

### AEROLINEA → VUELO
Una aerolínea puede tener muchos vuelos.

### PASAJERO → BOLETO
Un pasajero puede comprar varios boletos.

### VUELO → BOLETO
Un vuelo puede tener muchos boletos.

### BOLETO → EQUIPAJE
Un boleto puede registrar varios equipajes.

---

# 💾 Scripts DDL (CREATE TABLE)

## TABLA AEROLINEA

```sql
CREATE TABLE AEROLINEA (
    ID_AER NUMBER PRIMARY KEY,
    NOM_AER VARCHAR2(100) NOT NULL,
    COD_IATA VARCHAR2(10) UNIQUE NOT NULL,
    PAIS_ORI VARCHAR2(50) NOT NULL
);
```

---

## TABLA PASAJERO

```sql
CREATE TABLE PASAJERO (
    ID_PAS NUMBER PRIMARY KEY,
    NOM_PAS VARCHAR2(50) NOT NULL,
    APE_PAS VARCHAR2(50) NOT NULL,
    PASP_PAS VARCHAR2(20) UNIQUE NOT NULL,
    NAC_PAS VARCHAR2(50) NOT NULL
);
```

---

## TABLA VUELO

```sql
CREATE TABLE VUELO (
    ID_VUE NUMBER PRIMARY KEY,
    COD_VUE VARCHAR2(20) UNIQUE NOT NULL,
    ORI_VUE VARCHAR2(50) NOT NULL,
    DES_VUE VARCHAR2(50) NOT NULL,
    FEC_SAL_VUE DATE NOT NULL,
    ID_AER_PER NUMBER NOT NULL,

    CONSTRAINT FK_VUE_AER
    FOREIGN KEY (ID_AER_PER)
    REFERENCES AEROLINEA(ID_AER)
    ON DELETE CASCADE
);
```

---

## TABLA BOLETO

```sql
CREATE TABLE BOLETO (
    ID_BOL NUMBER PRIMARY KEY,
    ID_PAS_PER NUMBER NOT NULL,
    ID_VUE_PER NUMBER NOT NULL,
    ASI_BOL VARCHAR2(10) NOT NULL,
    PRE_BOL NUMBER(8,2) NOT NULL,

    CONSTRAINT CHK_PRE_BOL
    CHECK (PRE_BOL > 0),

    CONSTRAINT FK_BOL_PAS
    FOREIGN KEY (ID_PAS_PER)
    REFERENCES PASAJERO(ID_PAS)
    ON DELETE CASCADE,

    CONSTRAINT FK_BOL_VUE
    FOREIGN KEY (ID_VUE_PER)
    REFERENCES VUELO(ID_VUE)
    ON DELETE CASCADE
);
```

---

## TABLA EQUIPAJE

```sql
CREATE TABLE EQUIPAJE (
    ID_EQU NUMBER PRIMARY KEY,
    ID_BOL_PER NUMBER NOT NULL,
    PES_BOL NUMBER(5,2) NOT NULL,
    TIP_BOL VARCHAR2(30) NOT NULL,

    CONSTRAINT CHK_PES_BOL
    CHECK (PES_BOL > 0),

    CONSTRAINT FK_EQU_BOL
    FOREIGN KEY (ID_BOL_PER)
    REFERENCES BOLETO(ID_BOL)
    ON DELETE CASCADE
);
```

---

# 📚 Explicación de restricciones utilizadas

## PRIMARY KEY (PK)

Se utilizó para identificar de manera única cada registro.

Ejemplo:

```sql
ID_AER NUMBER PRIMARY KEY
```

---

## FOREIGN KEY (FK)

Permite relacionar tablas entre sí.

Ejemplo:

```sql
FOREIGN KEY (ID_AER_PER)
REFERENCES AEROLINEA(ID_AER)
```

---

## UNIQUE

Evita valores repetidos.

Ejemplo:

```sql
COD_IATA VARCHAR2(10) UNIQUE
```

---

## NOT NULL

Obliga a ingresar un valor.

Ejemplo:

```sql
NOM_AER VARCHAR2(100) NOT NULL
```

---

## CHECK

Permite validar condiciones.

Ejemplo:

```sql
CHECK (PRE_BOL > 0)
```

---

## ON DELETE CASCADE

Permite eliminar automáticamente registros relacionados.

Ejemplo:

Si se elimina una aerolínea, también se eliminan:

- vuelos
- boletos
- equipajes relacionados

---

# 📌 PARTE 2 — DML E INTEGRIDAD

# ➕ INSERT válidos

```sql
INSERT INTO AEROLINEA
VALUES (1, 'LATAM Airlines', 'LA', 'Chile');

INSERT INTO AEROLINEA
VALUES (2, 'Avianca', 'AV', 'Colombia');

INSERT INTO PASAJERO
VALUES (1, 'Pedro', 'Acaro', 'EC123456', 'Ecuatoriana');

INSERT INTO PASAJERO
VALUES (2, 'Maria', 'Lopez', 'EC654321', 'Peruana');

INSERT INTO VUELO
VALUES (
    1,
    'LA450',
    'Quito',
    'Madrid',
    TO_DATE('2026-06-15', 'YYYY-MM-DD'),
    1
);

INSERT INTO VUELO
VALUES (
    2,
    'AV210',
    'Guayaquil',
    'Bogota',
    TO_DATE('2026-07-10', 'YYYY-MM-DD'),
    2
);

INSERT INTO BOLETO
VALUES (
    1,
    1,
    1,
    'A12',
    850.50
);

INSERT INTO BOLETO
VALUES (
    2,
    2,
    2,
    'B08',
    420.75
);

INSERT INTO EQUIPAJE
VALUES (
    1,
    1,
    23.50,
    'Maleta'
);

INSERT INTO EQUIPAJE
VALUES (
    2,
    2,
    15.00,
    'Mochila'
);
```

---

# ❌ Error ORA-02291

## Consulta

```sql
INSERT INTO BOLETO
VALUES (
    3,
    99,
    1,
    'C10',
    500
);
```

## Explicación

El error ocurre porque el pasajero con ID 99 no existe en la tabla PASAJERO.

Esto viola la integridad referencial de la FOREIGN KEY.

---

# ✏️ UPDATE seguro

```sql
UPDATE BOLETO
SET PRE_BOL = 900
WHERE ID_BOL = 1;
```

## Explicación

Se utilizó WHERE para evitar modificar todos los registros de la tabla.

---

# 🗑️ DELETE con integridad referencial

```sql
DELETE FROM AEROLINEA
WHERE ID_AER = 1;
```

## Explicación

Gracias al uso de:

```sql
ON DELETE CASCADE
```

también se eliminarán automáticamente:

- vuelos relacionados
- boletos relacionados
- equipajes relacionados

---

# 📌 PARTE 3 — CONSULTAS SQL

# 🔍 Consulta usando IN

```sql
SELECT *
FROM VUELO
WHERE ORI_VUE IN ('Quito', 'Guayaquil');
```

---

# 🔍 Consulta usando LIKE

```sql
SELECT *
FROM PASAJERO
WHERE NOM_PAS LIKE 'P%';
```

---

# 🔍 Consulta usando BETWEEN

```sql
SELECT *
FROM BOLETO
WHERE PRE_BOL BETWEEN 400 AND 900;
```

---

# 🔍 Consulta usando MAX

```sql
SELECT MAX(PRE_BOL) AS BOLETO_MAS_CARO
FROM BOLETO;
```

---

# 🔍 Consulta usando AVG

```sql
SELECT AVG(PRE_BOL) AS PROMEDIO_PRECIOS
FROM BOLETO;
```

---

# 🔍 Consulta usando JOIN

```sql
SELECT
    P.NOM_PAS,
    P.APE_PAS,
    V.COD_VUE,
    A.NOM_AER,
    B.ASI_BOL
FROM PASAJERO P
JOIN BOLETO B
    ON P.ID_PAS = B.ID_PAS_PER
JOIN VUELO V
    ON B.ID_VUE_PER = V.ID_VUE
JOIN AEROLINEA A
    ON V.ID_AER_PER = A.ID_AER;
```

---

# 📌 PARTE 4 — ANÁLISIS PROFESIONAL

# ⚛️ Atomicidad

La atomicidad garantiza que todas las operaciones de una transacción se ejecuten completamente o no se ejecute ninguna.

Ejemplo:

Si se registra un boleto y ocurre un error al registrar el equipaje, toda la transacción debe revertirse usando:

```sql
ROLLBACK;
```

---

# ⚠️ DELETE sin WHERE

Ejemplo:

```sql
DELETE FROM PASAJERO;
```

Esto eliminaría todos los registros de la tabla PASAJERO.

Por seguridad siempre debe utilizarse la cláusula WHERE.

---

# 🔗 ON DELETE CASCADE

ON DELETE CASCADE permite eliminar automáticamente registros relacionados.

Ejemplo:

Al eliminar una aerolínea también se eliminan:

- vuelos
- boletos
- equipajes relacionados

Esto evita registros huérfanos y mantiene la integridad referencial.

---

# 📷 Evidencias solicitadas

## El repositorio GitHub debe contener:

- README.md
- Scripts SQL
- Capturas Oracle
- Fotos del desarrollo manual
- Mínimo 3 commits

---

# ✅ Tecnologías utilizadas

- Oracle SQL
- SQL Developer
- GitHub
- Mermaid Diagram

---

# 👨‍💻 Autor

**Sebastián Acaro**  
Universidad Técnica de Ambato  
Facultad de Ingeniería en Sistemas
