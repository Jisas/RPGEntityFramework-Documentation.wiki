Las definiciones son la columna vertebral de datos del framework. Utilizan `ScriptableObjects` para permitir que el diseño de juego ocurra en el Inspector de Unity, desacoplado del código fuente.

---

## RPGDefinition

`RPGDefinition` es la **clase base abstracta** de la que heredan todas las demás definiciones del framework (Raza, Clase, Habilidades, etc.). Su propósito es estandarizar la identificación y la representación visual de cualquier objeto de datos.

### 📋 Propiedades Base

| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `ID` | `string` | Un identificador único global (GUID) generado automáticamente. |
| `Icon` | `Sprite` | La representación visual del objeto en la UI (inventarios, árboles de habilidades, etc.). |

### 🛠️ Detalles Técnicos
* **Generación de ID:** El sistema utiliza `OnValidate()` para asegurar que, en cuanto crees un asset en Unity, este reciba un ID único si no tiene uno.
* **Persistencia:** En el editor, utiliza `SetDirty` para asegurar que el ID generado se guarde correctamente en el asset.

---

## RaceDefinition

La `RaceDefinition` hereda de `RPGDefinition` y actúa como la piedra angular de la identidad de una entidad. Define las estadísticas iniciales, las habilidades innatas y las restricciones de progresión.

### 📋 Campos del Inspector

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Race Name` | `string` | El nombre visual de la raza. |
| `Description` | `string` | Bloque de texto para lore o detalles técnicos. |
| `Base Attributes` | `List<AttributeValue>` | Atributos iniciales que se otorgan a la entidad al ser creada. |
| `Available SubRaces` | `List<SubRaceDefinition>` | Sub-razas compatibles con esta raza base. |
| `Available Classes` | `List<ClassDefinition>` | Clases que esta raza tiene permitido elegir. |
| `Racial Abilities` | `List<AbilityDefinition>` | Habilidades que se inyectan automáticamente en la entidad. |

---

### ⚙️ Funcionamiento en el Framework

Cuando el `RPGEntityBuilder` procesa una `RaceDefinition` a través del método `WithRace()`, ocurren las siguientes acciones automáticas:

1. **Persistencia de Identidad:** El modelo guarda una referencia directa al asset en `RaceDef`.
2. **Inyección de Atributos:** Se recorre la lista `baseAttributes` y se suman sus valores al diccionario global de la entidad.
3. **Registro de Habilidades:** Cada habilidad en `racialAbilities` se añade a la lista de capacidades de la entidad, evitando duplicados si ya existieran.

---

### 🛠️ Ejemplo de Configuración

Si creas un asset de "Enano":
* **Base Attributes:** Podrías añadir `Constitution: 12` y `Strength: 10`.
* **Racial Abilities:** Podrías añadir una habilidad llamada "Resistencia al Veneno".
* **Available Classes:** Podrías restringirlo para que solo pueda ser "Guerrero" o "Clérigo".

> [!TIP]
> Puedes crear tantas variaciones de razas como quieras desde el menú:
> `Create > RPG Entity Framework > Definitions > Race Definition`.

---

## SubRaceDefinition

La `SubRaceDefinition` permite crear especializaciones dentro de una raza base. Es un `ScriptableObject` que hereda de `RPGDefinition` y se utiliza para aplicar modificadores adicionales tanto en estadísticas como en habilidades únicas que no pertenecen a la raza general.

### 📋 Campos del Inspector

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Sub Race Name` | `string` | El nombre de la sub-raza (ej: "Elfo de Sangre", "Enano de las Montañas"). |
| `Description` | `string (TextArea)` | Espacio para detallar las particularidades de esta especialización. |
| `Bonus Attributes` | `List<AttributeValue>` | Lista de atributos extra que se sumarán a los atributos base de la raza. |
| `Sub Racial Abilities` | `List<AbilityDefinition>` | Habilidades exclusivas que solo se obtienen al elegir esta sub-raza. |

---

### ⚙️ Funcionamiento en el Framework

Dentro del flujo de construcción del `RPGEntityBuilder`, la `SubRaceDefinition` actúa como una capa de inyección secundaria:

1. **Referencia en el Modelo:** El `RPGEntityModel` almacena el asset en la propiedad `SubRaceDef` para futuras consultas de lógica o UI.
2. **Acumulación de Bonos:** A diferencia de la raza que establece valores base, la sub-raza añade valores adicionales a los atributos ya existentes en el acumulador.
3. **Extensión de Habilidades:** Las habilidades definidas en `subRacialAbilities` se filtran para evitar duplicados y se añaden a la lista global de la entidad.

---

### 🛠️ Ejemplo de Configuración

Si tienes una raza "Elfo" y creas una sub-raza "Elfo Oscuro":
* **Bonus Attributes:** Podrías añadir `Agilidad: +2` e `Inteligencia: +1`.
* **Sub Racial Abilities:** Podrías incluir una habilidad de "Visión Nocturna" o "Resistencia a la Oscuridad".

> [!TIP]
> Recuerda que para que una sub-raza sea elegible, debe estar incluida en la lista `Available SubRaces` de la `RaceDefinition` correspondiente.

> [!NOTE]
> Puedes crear nuevas sub-razas desde el menú:  
> `Create > RPG Entity Framework > Definitions > SubRace Definition`.

---

## ClassDefinition

La `ClassDefinition` representa el arquetipo profesional o la especialización de combate de una entidad (ej: Guerrero, Mago, Pícaro). Al igual que la raza, es un `ScriptableObject` que hereda de `RPGDefinition` y define cómo se potencia el modelo base a través de bonificadores de estadísticas y nuevas opciones de progresión.

### 📋 Campos del Inspector

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Class Name` | `string` | El nombre público de la clase. |
| `Description` | `string (TextArea)` | Descripción detallada de las mecánicas o el rol de la clase. |
| `Bonus Attributes` | `List<AttributeValue>` | Lista de atributos que se suman a la entidad al adoptar esta clase. |
| `Available Sub-Classes` | `List<SubClassDefinition>` | Lista de especializaciones (sub-clases) disponibles para esta clase base. |

---

### ⚙️ Funcionamiento en el Framework

En el proceso de ensamblaje del `RPGEntityBuilder`, la `ClassDefinition` se procesa mediante el método `WithClass()`:

1. **Definición de Rol:** El `RPGEntityModel` resultante guarda una referencia al asset en la propiedad `ClassDef`.
2. **Combinación de Bonos:** El builder recorre la lista `bonusAttributes` y añade estos valores al acumulador global. Si la raza ya proporcionó un atributo (ej. Fuerza), el bono de clase se suma al valor existente.
3. **Restricción de Progresión:** Sirve como filtro lógico para determinar qué `SubClassDefinition` pueden aplicarse posteriormente.

---

### 🛠️ Ejemplo de Configuración

Si creas una clase "Guerrero":
* **Bonus Attributes:** Podrías asignar `Fuerza: +5` y `Constitución: +3`.
* **Available Sub-Classes:** Podrías añadir assets para "Berserker" o "Caballero".

> [!TIP]
> Aunque el framework permite asignar cualquier clase a cualquier raza, puedes usar la lista `availableClasses` dentro de una `RaceDefinition` para crear reglas de validación en tu lógica de creación de personajes.

> [!NOTE]
> Puedes crear nuevas clases desde el menú:  
> `Create > RPG Entity Framework > Definitions > Class Definition`.

---

## SubClassDefinition

La `SubClassDefinition` representa la especialización final de una entidad dentro de su profesión (ej: un "Guerrero" que se especializa en "Berserker" o un "Mago" en "Nigromante"). Es un `ScriptableObject` que hereda de `RPGDefinition` y se utiliza para aplicar los últimos ajustes de potencia y personalización al modelo de datos.

### 📋 Campos del Inspector

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Sub Class Name` | `string` | El nombre de la especialización (ej: "Paladín", "Asesino"). |
| `Description` | `string (TextArea)` | Explicación de las ventajas o el trasfondo de esta sub-clase. |
| `Bonus Attributes` | `List<AttributeValue>` | Lista de bonificadores de atributos que se añaden a los ya obtenidos por la raza y la clase base. |

---

### ⚙️ Funcionamiento en el Framework

En el flujo de construcción del `RPGEntityBuilder`, la `SubClassDefinition` se procesa mediante el método `WithSubClass()`:

1.  **Referencia de Especialización:** El `RPGEntityModel` almacena el asset en la propiedad `SubClassDef` para identificar la rama de especialización activa.
2.  **Inyección de Bonos Finales:** El builder recorre `bonusAttributes` y suma estos valores al diccionario global de la entidad. Esto permite un ajuste fino del balance (por ejemplo, dar un extra de "Fuerza" a un "Caballero" pero no a un "Mago de Guerra").
3.  **Jerarquía de Datos:** Actúa como el último eslabón en la cadena de construcción de atributos antes de generar el modelo final.

---

### 🛠️ Ejemplo de Configuración

Si tienes una clase "Mago" y creas una sub-clase "Piromante":
* **Bonus Attributes:** Podrías asignar `Inteligencia: +3` y `Poder de Fuego: +10`.

> [!TIP]
> Para que una sub-clase esté disponible en la creación o evolución del personaje, asegúrate de añadirla a la lista `Available Sub-Classes` de la `ClassDefinition` correspondiente.

> [!NOTE]
> Puedes crear nuevas sub-clases desde el menú:  
> `Create > RPG Entity Framework > Definitions > SubClass Definition`.

---

## AttributeDefinition

La `AttributeDefinition` es un `ScriptableObject` que define las estadísticas o propiedades numéricas de una entidad (ej: Fuerza, Agilidad, Inteligencia, Salud Máxima). Al heredar de `RPGDefinition`, cada atributo posee un identificador único y un icono, lo que facilita su representación en barras de estado o menús de estadísticas.

### 📋 Campos del Inspector

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Attribute Name` | `string` | El nombre del atributo tal como aparecerá en el juego. |
| `Description` | `string (TextArea)` | Explicación del efecto que tiene este atributo en las mecánicas. |

---

## AttributeValue (Clase Auxiliar)

`AttributeValue` es una clase serializable que actúa como un contenedor para asignar un valor numérico específico a una definición de atributo. Es la estructura que verás repetida en las listas de "Bonus Attributes" de las demás definiciones.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Attribute` | `AttributeDefinition` | Referencia al asset del atributo que se desea modificar. |
| `Value` | `float` | El valor numérico (positivo o negativo) que se asignará o sumará. |

---

### ⚙️ Funcionamiento en el Framework

Los atributos son el eje central del cálculo de poder en el **RPG Entity Framework**:

1.  **Consolidación:** El `RPGEntityBuilder` suma todos los `AttributeValue` encontrados en la Raza, Sub-raza, Clase y Sub-clase.
2.  **Almacenamiento en Memoria:** El resultado final se guarda en el diccionario `Attributes` del `RPGEntityModel`, donde la clave es el asset `AttributeDefinition`.
3.  **Acceso Rápido:** Gracias al método `GetAttributeValue(AttributeDefinition attribute)`, cualquier sistema externo puede obtener el valor actual de forma segura y optimizada.

---

### 🛠️ Ejemplo de Configuración

Si deseas implementar un sistema de daño físico:
1.  Crea un asset `AttributeDefinition` llamado "Fuerza".
2.  En la `RaceDefinition` de un "Orco", añade un `AttributeValue` con el atributo "Fuerza" y valor `10`.
3.  En la `ClassDefinition` de "Guerrero", añade un `AttributeValue` con el atributo "Fuerza" y valor `5`.
4.  El `RPGEntityModel` resultante tendrá un valor total de `15` para el atributo "Fuerza".

> [!TIP]
> Al usar Assets (`AttributeDefinition`) como claves en lugar de strings, evitas errores de escritura (typos) y mejoras el rendimiento del diccionario.

> [!NOTE]
> Puedes crear nuevos atributos desde el menú:  
> `Create > RPG Entity Framework > Definitions > Attribute Definition`.

---

## StatDefinition

La `StatDefinition` es un `ScriptableObject` avanzado que hereda de `RPGDefinition`. A diferencia de los atributos (que son valores fijos), las estadísticas representan valores finales calculados (como Vida Máxima, Maná o Daño Físico) que dependen de la combinación de atributos y el nivel de la entidad.

### 📋 Campos del Inspector

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Stat Name` | `string` | Nombre descriptivo de la estadística. |
| `Base Value` | `float` | Valor inicial antes de aplicar cualquier modificador o escalado. |
| `Stat Tags` | `List<TagSelector>` | Etiquetas para categorizar la estadística (ej: `Defense.Physical`). |
| `Modifiers` | `List<AttributeScaling>` | Lista de atributos que afectan a esta estadística y cómo escalan. |

---

## AttributeScaling (Clase Auxiliar)

Define la relación matemática entre un atributo y la estadística.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Attribute` | `AttributeDefinition` | El atributo que servirá como base para el cálculo. |
| `Multiplier` | `float` | Factor de multiplicación lineal (usado si no se activa la curva). |
| `Scaling Curve` | `AnimationCurve` | Curva que define el multiplicador basado en el nivel (Eje X = Nivel, Eje Y = Multiplicador). |

---

### ⚙️ Lógica de Cálculo: `CalculateMaxValue`

El framework utiliza el método `CalculateMaxValue` para determinar el valor final de la estadística en tiempo de ejecución. La fórmula sigue esta lógica:

1.  **Punto de Partida:** Se inicia con el `baseValue`.
2.  **Procesamiento de Modificadores:** Por cada modificador en la lista:
    * Obtiene el valor actual del atributo desde el `RPGEntityModel`.
    * **Escalado por Curva:** Si `useCurve` es verdadero, evalúa la `scalingCurve` usando el nivel actual como entrada.
    * **Escalado Lineal:** Si es falso, multiplica el `multiplier` por el nivel actual.
3.  **Resultado:** El valor del atributo se multiplica por el escalado resultante y se suma al total.

---

### 🛠️ Ejemplo de Configuración: "Salud"

1.  **Base Value:** 100.
2.  **Modifier:** Atributo "Constitución".
3.  **Lógica:** * Si el personaje tiene 10 de Constitución y el multiplicador es 5, a nivel 1 la vida extra sería `10 * (5 * 1) = 50`.
    * Total Vida: `100 + 50 = 150`.

> [!TIP]
> El método `CalculateMaxValue` es `virtual`. Esto permite crear clases que hereden de `StatDefinition` para implementar lógicas personalizadas, como estadísticas que dependan de sistemas externos o integraciones con terceros.

> [!NOTE]
> Puedes crear nuevas definiciones de estadísticas desde el menú:  
> `Create > RPG Entity Framework > Definitions > Stat Definition`.

---

## AbilityDefinition

La `AbilityDefinition` es un **ScriptableObject** que hereda de `RPGDefinition`. Actúa como el plano maestro que define el comportamiento, costes y efectos de cualquier habilidad o ataque dentro del juego.

---

### 📋 Identidad y Tipo
Define la naturaleza básica de la habilidad y cómo la reconoce el sistema.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| **Ability Name** | `string` | Nombre legible de la habilidad. |
| **Ability Type** | `Enum` | **Active**: Ejecución manual. <br> **Passive**: Se activa por condiciones o siempre presente. |
| **Is Basic Attack** | `bool` | Si es verdadero, el sistema lo trata como el ataque por defecto de la entidad. |

---

##3 ⚙️ Mecánicas de Ejecución
Controla el tiempo y el flujo de lanzamiento de la habilidad.

* **Execution Type**: 
    * `Instant`: Ejecución inmediata.
    * `Cast`: Requiere un tiempo de espera estático.
    * `Charge`: Se mantiene para aumentar el poder según el tiempo.
* **Cast Time**: Tiempo (segundos) necesario para lanzar (solo tipo *Cast*).
* **Max Charge Time**: Tiempo máximo de carga (solo tipo *Charge*).
* **Recovery Time**: Tiempo de "bloqueo" de animación que no puede ser interrumpido.

---

### 🎯 Activación, Costes y Combos
Define el alcance, el gasto de recursos y la progresión de la habilidad.

#### Targeting
Utiliza `TargetType` para definir el alcance:
* **Self**: A uno mismo.
* **Targeted**: Requiere un objetivo seleccionado.
* **SkillShot**: Dispara un proyectil en una dirección.
* **AreaAroundSelf / AreaAtPoint**: Efectos de área (AoE).

#### Costs
Estructura `Cost` que vincula una `StatDefinition` (ej. Maná, Energía) con un valor numérico requerido para la ejecución.

### Combo System
Permite encadenar ataques mediante la referencia `Next Combo Ability`. Si se activa de nuevo dentro del `Combo Window Timer`, se dispara la siguiente habilidad en la cadena.

---

### ✨ Sistema de Efectos (AbilityEffect)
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

### 🛡️ Condicionales e Inhibidores
El dinamismo del sistema se apoya en dos pilares externos:

1.  **Passive Triggers (ConditionDefinition)**: Lista de `activationConditions` que el framework evalúa (ej. "Vida < 30%") antes de permitir la ejecución.
2.  **Estado Externo (InhibitorDefinition)**: Si un efecto aplica CC, inyecta un inhibidor que bloquea acciones específicas (movimiento, ataque, etc.) en el objetivo.

---

### 🛠️ Ejemplo de Configuración: "Bola de Fuego"

* **Execution**: `Type = Cast`, `Cast Time = 1.5s`.
* **Cost**: `Stat = Mana`, `Value = 20`.
* **Effect 1 (Directo)**: `Damage`, `ModifierTarget = StatCurrentValue`, `TargetStat = Health`, `Value = 50`.
* **Effect 2 (Escalado)**: `Use Scaling = true`, `TargetAttribute = Intelligence`, `Multiplier = 1.5`.
    * *Resultado Final: 50 + (1.5 * Inteligencia).*

> [!NOTE]
> **Ruta de creación:** > `Create > RPG Entity Framework > Definitions > Ability Definition`