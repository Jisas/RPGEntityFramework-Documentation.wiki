# 🏗️ Core API

## RPGEntityModel

El `RPGEntityModel` es el componente central de datos del **RPG Entity Framework**. Está diseñado como una **clase C# pura** (no hereda de `MonoBehaviour`), lo que garantiza que sea una estructura ligera, serializable y completamente desacoplada de la lógica de ejecución de Unity.

Actúa como el contenedor del "estado base" calculado de una entidad tras ser procesada por el sistema de construcción.

### 📋 Propiedades Principales

Para garantizar la integridad de los datos, la mayoría de las propiedades tienen un nivel de acceso `internal set`. Esto asegura que solo el framework pueda ensamblar la entidad, mientras que el resto de los sistemas pueden leer la información de forma segura.

| Propiedad | Tipo | Descripción |
| :--- | :--- | :--- |
| `EntityName` | `string` | Nombre identificador de la entidad. |
| `EntityLevel` | `int` | Nivel actual de la entidad, utilizado para el escalado de poder. |
| `RaceDef` | `RaceDefinition` | Referencia al ScriptableObject que define la raza base. |
| `SubRaceDef` | `SubRaceDefinition` | Referencia a la sub-raza opcional. |
| `ClassDef` | `ClassDefinition` | Referencia a la clase principal de la entidad. |
| `SubClassDef` | `SubClassDefinition` | Referencia a la especialización o sub-clase. |

### 📊 Diccionarios y Colecciones

El modelo consolida toda la información de las distintas definiciones en colecciones optimizadas para el acceso rápido:

* **`Attributes` (`Dictionary<AttributeDefinition, float>`)**: Mantiene un registro de todos los atributos (Fuerza, Agilidad, etc.) y sus valores base calculados.
* **`Abilities` (`List<AbilityDefinition>`)**: Una lista consolidada de todas las habilidades que la entidad ha desbloqueado a través de su raza, clase y nivel.

---

### ⚙️ Métodos del Modelo

#### `SetLevel(int newLevel)`
Permite actualizar el nivel de la entidad aplicando reglas de validación básicas.
* **Parámetro**: `int newLevel` - El nuevo nivel deseado.
* **Lógica**: Utiliza `UnityEngine.Mathf.Max(1, newLevel)` para asegurar que una entidad nunca tenga un nivel inferior a 1.

#### `GetAttributeValue(AttributeDefinition attribute)`
Es el método principal para consultar estadísticas desde otros sistemas (UI, Combate, etc.).
* **Seguridad**: Si el atributo solicitado no existe en el diccionario de la entidad, el método devuelve `0` en lugar de lanzar una excepción.

---

### 🛠️ Notas de Arquitectura

> [!IMPORTANT]
> **Patrón de Creación**
> El constructor de `RPGEntityModel` está marcado como `internal`. Esto significa que no se puede instanciar manualmente mediante `new RPGEntityModel()`. Para crear una entidad válida, se debe utilizar obligatoriamente el **RPGEntityBuilder**, lo que garantiza que todos los diccionarios y listas se inicialicen correctamente.

> [!TIP]
> Al ser una clase C# pura, este modelo es ideal para ser enviado a través de sistemas de red o para ser guardado en archivos JSON/Binarios, ya que no acarrea la complejidad de los componentes de Unity.

---

## RPGEntityBuilder

El `RPGEntityBuilder` implementa el patrón de diseño creacional **Builder** para facilitar la construcción fluida y segura de instancias de `RPGEntityModel`. Su función principal es recolectar y consolidar datos de diversas fuentes (`RaceDefinition`, `ClassDefinition`, etc.) antes de generar el producto final.

### 📋 Características Principales

* **Interfaz Fluida (Fluent API):** Permite encadenar métodos para una configuración de entidad legible y compacta.
* **Acumulación de Atributos:** Suma automáticamente los valores de atributos provenientes de la raza, clase y sub-clases durante el proceso de construcción.
* **Consolidación de Habilidades:** Evita duplicados al añadir habilidades heredadas de distintas definiciones.
* **Limpieza Automática:** El builder se reinicia tras cada llamada a `Build()`, quedando listo para una nueva construcción.

---

### ⚙️ Métodos de Configuración

Permiten establecer los parámetros básicos de identidad y progresión del modelo.

| Método | Parámetros | Descripción |
| :--- | :--- | :--- |
| `SetName` | `string name` | Establece el nombre identificador de la entidad. |
| `SetLevel` | `int level` | Define el nivel inicial de la entidad a través del modelo. |

---

### 💉 Inyección de Definiciones

Estos métodos extraen la lógica de datos de los `ScriptableObjects` y la inyectan en las colecciones temporales del builder. Todos devuelven la instancia actual del builder (`this`) para permitir el encadenamiento.

| Método | Definición (SO) | Acción Realizada |
| :--- | :--- | :--- |
| `WithRace` | `RaceDefinition` | Asigna la raza y añade sus atributos base y habilidades raciales al acumulador. |
| `WithSubRace` | `SubRaceDefinition` | Añade bonificadores de atributos y habilidades específicas de la sub-raza. |
| `WithClass` | `ClassDefinition` | Define la clase y suma los bonos de atributos correspondientes. |
| `WithSubClass` | `SubClassDefinition` | Añade especializaciones y bonos adicionales de la sub-clase. |
| `FromPreset` | `EntityPresetDefinition` | Configura automáticamente nombre, nivel, raza, clase y extras a partir de un objeto predefinido. |

---

### 🚀 Finalización

#### `Build()`
Es el método de cierre que ensambla el `RPGEntityModel` final.
1. Transfiere los atributos acumulados al diccionario del modelo.
2. Transfiere la lista de habilidades consolidadas.
3. Llama internamente a `Reset()` para limpiar el estado del builder.
4. **Retorno:** Una instancia completa de `RPGEntityModel`.

---

### 🛠️ Ejemplo de Implementación

```csharp
// Ejemplo de creación manual fluida
RPGEntityModel player = new RPGEntityBuilder()
    .SetName("Arthas")
    .SetLevel(10)
    .WithRace(humanRaceAsset)
    .WithClass(paladinClassAsset)
    .Build();