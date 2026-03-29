## 🏗️ Arquitectura Base (Core API)

El framework mantiene una estricta separación de responsabilidades, desacoplando la definición de los datos (`ScriptableObjects`), la lógica de ejecución en tiempo real (`MonoBehaviours`) y el proceso de ensamblaje (Patrón Builder).

### 1. Construcción y Modelado de Datos (Data & Construction)

#### `RPGEntityModel`
Actúa como el contenedor de datos en memoria para una entidad ensamblada. Es una clase C# pura (no hereda de `MonoBehaviour`), lo que la hace ligera y serializable.
* **Propiedades Clave:** Almacena referencias a las definiciones de la entidad (`RaceDef`, `ClassDef`, etc.), su nivel actual (`EntityLevel`), y mantiene diccionarios y listas consolidadas para sus `Attributes` y `Abilities`.
* **Uso:** Representa el "estado base" calculado de una entidad antes de aplicar modificadores en tiempo de ejecución.

#### `RPGEntityBuilder`
Implementa el patrón de diseño creacional *Builder* para ensamblar de forma fluida y segura un `RPGEntityModel`.
* **Métodos Clave:** `SetName()`, `SetLevel()`, `WithRace()`, `WithClass()`.
* **Comportamiento:** Al encadenar estos métodos, el builder acumula y suma automáticamente los atributos y habilidades. El método `Build()` devuelve el modelo finalizado y reinicia el estado del builder para la siguiente construcción.

---

### 2. Controladores en Tiempo de Ejecución (Runtime Controllers)

#### `RPGEntityManager`
Es el componente central (`MonoBehaviour`) que representa la entidad lógica en la escena. Debe inicializarse antes que otros sistemas.
* **Gestión de Ciclo de Vida:** Inicializa la entidad usando el Builder (opcionalmente a través de un `EntityPresetDefinition`) y gestiona estadísticas en tiempo real (HP, MP, Stamina), aplicando modificadores y curvas (`OnLevelUp()`).
* **Gestión de Inhibidores:** Administra el estado de control de la entidad. 
  > ⚠️ **Nota de Arquitectura:** Los inhibidores **no son acumulativos**. Solo puede existir un inhibidor activo a la vez. Si se aplica un inhibidor nuevo, el anterior se remueve automáticamente y se reemplaza por el tiempo del nuevo, manteniendo la representación visual externa siempre sincronizada.
* **Eventos:** Expone tanto C# `Actions` (para sistemas guiados por código) como `UnityEvents` (para integración directa con la UI).

#### `RPGAbilityProcessor`
Componente adjunto al manager responsable de toda la lógica de ejecución de habilidades.
* **Flujo de Ejecución:** Gestiona el inicio de casteo, canalización de carga, ejecución, interrupciones y enfriamiento (cooldowns).
* **Resolución:** Aplica efectos sobre los objetivos (modificadores de stats, curas, daños) y dispara animaciones comunicándose con el `Animator`.
* **Integración:** Reacciona a *ticks* pasivos de habilidades y reporta el progreso mediante eventos (`OnAbilityCasting`, `OnAbilityCharging`).