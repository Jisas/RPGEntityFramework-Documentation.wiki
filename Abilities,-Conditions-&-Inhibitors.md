# ⚔️ AbilityDefinition

La `AbilityDefinition` es un **ScriptableObject** que hereda de `RPGDefinition`. Actúa como el plano maestro que define el comportamiento, costes y efectos de cualquier habilidad o ataque dentro del juego.

---

## 📋 Identidad y Tipo
Define la naturaleza básica de la habilidad y cómo la reconoce el sistema.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| **Ability Name** | `string` | Nombre legible de la habilidad. |
| **Ability Type** | `Enum` | **Active**: Ejecución manual. <br> **Passive**: Se activa por condiciones o siempre presente. |
| **Is Basic Attack** | `bool` | Si es verdadero, el sistema lo trata como el ataque por defecto de la entidad. |

---

## ⚙️ Mecánicas de Ejecución
Controla el tiempo y el flujo de lanzamiento de la habilidad.

* **Execution Type**: 
    * `Instant`: Ejecución inmediata.
    * `Cast`: Requiere un tiempo de espera estático.
    * `Charge`: Se mantiene para aumentar el poder según el tiempo.
* **Cast Time**: Tiempo (segundos) necesario para lanzar (solo tipo *Cast*).
* **Max Charge Time**: Tiempo máximo de carga (solo tipo *Charge*).
* **Recovery Time**: Tiempo de "bloqueo" de animación que no puede ser interrumpido.

---

## 🎯 Activación, Costes y Combos
Define el alcance, el gasto de recursos y la progresión de la habilidad.

### Targeting
Utiliza `TargetType` para definir el alcance:
* **Self**: A uno mismo.
* **Targeted**: Requiere un objetivo seleccionado.
* **SkillShot**: Dispara un proyectil en una dirección.
* **AreaAroundSelf / AreaAtPoint**: Efectos de área (AoE).

### Costs
Estructura `Cost` que vincula una `StatDefinition` (ej. Maná, Energía) con un valor numérico requerido para la ejecución.

### Combo System
Permite encadenar ataques mediante la referencia `Next Combo Ability`. Si se activa de nuevo dentro del `Combo Window Timer`, se dispara la siguiente habilidad en la cadena.

---

## ✨ Sistema de Efectos (AbilityEffect)
Una habilidad puede disparar múltiples efectos simultáneos, cada uno con su propia lógica de configuración:

> [!TIP]
> Los efectos son modulares. Una "Bola de Fuego" puede tener un efecto de **Daño Directo** y otro de **Quemadura (DoT)** al mismo tiempo.

| Sección | Descripción |
| :--- | :--- |
| **Modificación** | Define el `ModifierTarget`: valor actual, máximo o atributo base. |
| **Escalado** | Si `Use Scaling` es true, el efecto se multiplica por un atributo (ej. Fuerza o Inteligencia). |
| **Crowd Control** | Asigna un `InhibitorDefinition` (ej. Stun, Silencio) al objetivo. |
| **Over Time** | Define `Duration` y `Tick Interval` para crear efectos DoT o HoT. |
| **Counters** | Escala el efecto según "cargas" lógicas acumuladas en la entidad. |

---

## 🛡️ Condicionales e Inhibidores
El dinamismo del sistema se apoya en dos pilares externos:

1.  **Passive Triggers (ConditionDefinition)**: Lista de `activationConditions` que el framework evalúa (ej. "Vida < 30%") antes de permitir la ejecución.
2.  **Estado Externo (InhibitorDefinition)**: Si un efecto aplica CC, inyecta un inhibidor que bloquea acciones específicas (movimiento, ataque, etc.) en el objetivo.

---

## 🛠️ Ejemplo de Configuración: "Bola de Fuego"

* **Execution**: `Type = Cast`, `Cast Time = 1.5s`.
* **Cost**: `Stat = Mana`, `Value = 20`.
* **Effect 1 (Directo)**: `Damage`, `ModifierTarget = StatCurrentValue`, `TargetStat = Health`, `Value = 50`.
* **Effect 2 (Escalado)**: `Use Scaling = true`, `TargetAttribute = Intelligence`, `Multiplier = 1.5`.
    * *Resultado Final: 50 + (1.5 * Inteligencia).*

> [!NOTE]
> **Ruta de creación:** > `Create > RPG Entity Framework > Definitions > Ability Definition`

---

# ConditionSystem (Condiciones)

El sistema de condiciones permite inyectar lógica de evaluación en las habilidades y efectos. Una condición es un validador que devuelve `true` o `false` basándose en el estado del juego, la entidad o el entorno.

---

### 🟢 ConditionDefinition (Base Abstracta)

Es la clase base de la que heredan todas las lógicas de validación. Al ser un `ScriptableObject`, permite crear assets de configuración reutilizables entre diferentes habilidades.

| Método | Descripción |
| :--- | :--- |
| `Evaluate(model, manager)` | Método principal que contiene la lógica. Recibe el modelo de datos y el manager de ejecución para realizar las comprobaciones. |

---

### 📦 Catálogo de Condiciones (Built-in)

El framework incluye una serie de condiciones listas para usar que cubren la mayoría de necesidades de un RPG:

| Condición | Descripción | Configuración Clave |
| :--- | :--- | :--- |
| **AttributeCondition** | Compara el valor de un `AttributeDefinition`. | Operador (>, <, ==) y Valor objetivo. |
| **StatsCondition** | Compara estadísticas (Vida, Maná, etc.). | Soporta chequeo por **Valor Fijo** o **Porcentaje**. |
| **LevelCondition** | Valida si la entidad tiene el nivel requerido. | Opción de "Nivel exacto" o "Nivel mínimo". |
| **ChanceCondition** | Determina el éxito basado en probabilidad aleatoria. | Rango de 0% a 100%. |
| **ProximityCondition** | Detecta entidades cercanas en un radio 3D. | Radio de búsqueda, capa (Layer) y cantidad mínima. |
| **LogicCounterCondition** | Basada en contadores lógicos (ej: "Tras 3 ataques"). | ID del contador y opción de resetear tras éxito. |
| **CompositeCondition** | Permite crear lógica compleja combinando otras condiciones. | Operadores lógicos: **AND**, **OR**, **NOT**. |

---

### 🛠️ Creación de Condiciones Personalizadas

Una de las mayores potencias del framework es su extensibilidad. El usuario puede crear nuevas estrategias de condición de dos formas:

#### 1. Manualmente (Código)
Cualquier clase que herede de `ConditionDefinition` aparecerá automáticamente en el sistema. Solo es necesario implementar el override de `Evaluate`.

#### 2. Herramienta de Editor (Recomendado)
El framework incluye un asistente de creación para agilizar el workflow. Esta herramienta genera automáticamente el script con la estructura correcta y lo registra en los menús de Unity.

**Cómo acceder:**
* Ir a: `Tools > RPG Entity Framework > Create > New Condition Strategy`
* O mediante clic derecho en el Project: `Create > RPG Entity Framework > Scripts > Condition Strategy`

> [!IMPORTANT]
> **El Workflow de la Herramienta:**
> Al usar el `ConditionStrategyCreatorWindow`, el framework se encarga de:
> 1. Crear el archivo `.cs` con el nombre indicado.
> 2. Añadir el atributo `[CreateAssetMenu]` con la ruta correcta.
> 3. Refrescar la base de datos de assets para que puedas crear la instancia del ScriptableObject inmediatamente.

---

### 💡 Ejemplo: Lógica de "Berserker" (Composite)
Puedes crear una habilidad que solo se active si:
1. **StatsCondition**: Vida < 25% **AND**
2. **ProximityCondition**: Hay más de 3 enemigos cerca.

Utilizando una **CompositeCondition** en modo `AND`, arrastras las otras dos condiciones a su lista y el framework se encarga de resolver la lógica booleana completa.