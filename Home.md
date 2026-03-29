# 📖 Welcome to the RPG Entity Framework Wiki

El **RPG Entity Framework** es una solución arquitectónica modular y altamente escalable diseñada para Unity. Su objetivo principal es resolver la complejidad inherente al desarrollo de juegos de rol (RPG), proporcionando un ecosistema robusto basado en **Data-Driven Design** para la creación, gestión y evolución de entidades complejas.

> **Desarrollado por:** Jesús Carrero

---

## 📑 Tabla de Contenidos
1. [Características Principales](#-características-principales)
2. [Arquitectura Base (Core API)](#-arquitectura-base-core-api)
   - [Construcción y Modelado de Datos](#1-construcción-y-modelado-de-datos-data--construction)
   - [Controladores en Tiempo de Ejecución](#2-controladores-en-tiempo-de-ejecución-runtime-controllers)
   - [Sistema de Combate e Interacciones](#3-sistema-de-combate-e-interacciones-combat--interactions)
   - [Base de Datos y Herramientas de Editor](#4-base-de-datos-y-herramientas-de-editor-database--tools)

---

## 🎯 Características Principales

* **Gestión Jerárquica de Entidades:** Permite la composición profunda de personajes mediante la suma de Razas, Subrazas, Clases y Subclases.
* **Sistema de Atributos y Estadísticas:** Automatiza el cálculo matemático de estadísticas basándose en atributos base y curvas de progresión por nivel.
* **Procesamiento de Habilidades:** Centraliza la ejecución, tiempos de carga (*cast/charge*), enfriamiento (*cooldowns*) e interrupciones.
* **Flujo de Trabajo Automatizado:** Herramientas de editor personalizadas que optimizan la creación y registro de datos, reduciendo el error humano.

---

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

---

### 3. Sistema de Combate e Interacciones (Combat & Interactions)

#### `RPGWeapon`
Representa el modelo físico de un arma y actúa como un inyector de habilidades temporales.
* **Inyección Dinámica:** Al equiparse (`OnEquip`), inyecta dinámicamente sus habilidades (`basicAttack`, `chargedAttack`, `specialSkill`) dentro del `RPGAbilityProcessor` del portador. Al desequiparse, las retira limpiamente.
* **Control:** Contiene métodos públicos listos para ser conectados a un Player Controller.

#### `RPGHitLink`
El puente físico (Hitbox) entre las colisiones de Unity y el sistema lógico de habilidades.
* **Delegación:** Se configura con una referencia al *Caster* y a la *AbilityDefinition*. Al detectar un `OnTriggerEnter` válido, delega inmediatamente la resolución del impacto al procesador de origen mediante `RegisterExternalHit()`.

---

### 4. Base de Datos y Herramientas de Editor (Database & Tools)

#### `RPGEntityDatabase`
Un `ScriptableObject` (Singleton) para acceso global de solo lectura en tiempo de ejecución.
* **Centralización:** Contiene todas las definiciones del juego (Razas, Clases, Habilidades, Atributos) indexadas.
* **Rendimiento:** Genera un diccionario interno (`_idLookup`) en su inicialización para permitir búsquedas ultrarrápidas en tiempo constante (`O(1)`).

#### `RPGDatabaseWindow`
Ventana del editor (`EditorWindow`) construida con UI Toolkit para gestionar la base de datos.
* **Automatización:** Permite crear, listar, buscar y editar `ScriptableObjects` directamente desde el editor.
* **Sincronización:** Asegura automáticamente que los nombres de los archivos físicos en disco coincidan siempre con el nombre interno de la definición.

---