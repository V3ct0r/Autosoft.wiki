# Módulo Contabilidad

El módulo de **Contabilidad** permite llevar el registro completo de las operaciones contables de la empresa, incluyendo el plan de cuentas, asientos contables, centros de costos y terceros.

## Acceso al Módulo


## Estructura del Módulo

### Ficheros

Los ficheros contienen los maestros y catálogos base del sistema contable:

#### [Plan de Cuentas](Plan-de-Cuentas)
Estructura jerárquica de las cuentas contables de la empresa (activos, pasivos, patrimonio, ingresos, gastos y costos).

**Acceso**: `Gestiones → Contabilidad → Ficheros → Plan de Cuentas`

#### [Centro de Costos](Centro-de-Costos)
Clasificación de gastos e ingresos por departamentos, proyectos o áreas de negocio para análisis de rentabilidad.

**Acceso**: `Gestiones → Contabilidad → Ficheros → Centro de Costos`

#### [Terceros](Terceros)
Registro de personas naturales o jurídicas (clientes, proveedores, empleados) con información fiscal y de contacto.

**Acceso**: `Gestiones → Contabilidad → Ficheros → Terceros`

---

### Procesos

Los procesos contables permiten registrar las operaciones diarias:

#### [Asientos Diferidos](Asientos-Diferidos)
Registro de asientos contables con fecha futura para operaciones programadas o recurrentes.

**Acceso**: `Gestiones → Contabilidad → Procesos → Asientos Diferidos`

**Casos de uso**:
- Provisiones mensuales
- Depreciaciones programadas
- Asientos de cierre proyectados

#### [Asientos Actuales](Asientos-Actuales)
Registro de asientos contables del período activo con efecto inmediato en los estados financieros.

**Acceso**: `Gestiones → Contabilidad → Procesos → Asientos Actuales`

**Casos de uso**:
- Comprobantes de diario
- Ajustes contables
- Asientos de nómina
- Asientos de bancos

---

### Informes

Los informes contables generan reportes para análisis y cumplimiento legal:

#### Informes Disponibles

| Informe | Descripción |
|---------|-------------|
| **Libro Diario** | Registro cronológico de todos los asientos contables |
| **Libro Mayor** | Movimientos por cada cuenta del plan de cuentas |
| **Balance de Comprobación** | Saldos de todas las cuentas en un período |
| **Balance General** | Estado de situación financiera (activos, pasivos y patrimonio) |
| **Estado de Resultados** | Resumen de ingresos, gastos y utilidad del período |
| **Auxiliar de Terceros** | Movimientos detallados por cliente/proveedor |
| **Auxiliar por Centro de Costos** | Análisis de gastos e ingresos por centro de costos |

**Acceso**: `Gestiones → Contabilidad → Informes → [Seleccionar informe]`

---

## Flujo de Trabajo Típico

1. **Configuración inicial**:
   - Crear el Plan de Cuentas
   - Definir Centros de Costos
   - Registrar Terceros (clientes/proveedores)

2. **Operación diaria**:
   - Registrar Asientos Actuales de las operaciones del día
   - Revisar y aprobar asientos

3. **Cierre de período**:
   - Generar informes contables
   - Realizar ajustes necesarios
   - Cerrar el período contable

---

## Conceptos Importantes

### Período Contable
Rango de fechas activo para el registro de operaciones. Debe estar abierto para poder registrar asientos.

### Cuadre Contable
El total del Debe siempre debe ser igual al total del Haber en cada asiento.

### Tipos de Cuenta
- **Detalle**: Cuentas en las que se registran movimientos
- **Mayor**: Cuentas agrupadoras que totalizan subcuentas

---

## Siguientes Pasos

- Ver [Plan de Cuentas](Plan-de-Cuentas) para configurar la estructura contable
- Ver [Asientos Actuales](Asientos-Actuales) para registrar operaciones
- Ver [Informes Contables](Informes-Contabilidad) para generar reportes

---

[← Volver al inicio](Home)


# Módulo Contabilidad

Breve descripción: qué hace este módulo (registro de asientos, control de cuentas, centros de costos, etc.).

## Menú principal

- Gestiones → Contabilidad

## Submenús

### Ficheros

- Plan de Cuentas  
- Centro de Costos  
- Terceros  

### Procesos

- Asientos Diferidos  
- Asientos Actuales  

### Informes

- (Lista de informes que tengas aquí, por ejemplo:  
  - Libro Diario  
  - Balance de Comprobación  
  - Estado de Resultados  
  - etc.)
