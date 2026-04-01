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