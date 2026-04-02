<div align="center">
  <img src="https://github.com/Jisas/RPGEntityFramework-Documentation/blob/main/Resources/Images/Mascot_Icon.png" width="85" align="center" />
  <h1>Welcome to the RPG Entity Framework Wiki</h1>
</div>

The **RPG Entity Framework** is a modular and highly scalable architectural solution designed for Unity. Its primary goal is to address the inherent complexity of role-playing game (RPG) development by providing a robust ecosystem based on **Data-Driven Design** for the creation, management, and evolution of complex entities.

> **Developed by:** Jesús Carrero (Jisas)

---

## 🎯 Key Features

* **Hierarchical Entity Management:** Enables deep character composition by combining Races, Subraces, Classes, and Subclasses.
* **Attributes and Statistics System:** Automates the mathematical calculation of statistics based on base attributes and level progression curves.
* **Skill Processing:** Centralizes execution, cast/charge times, cooldowns, and interrupts.
* **Automated Workflow:** Custom editor tools that optimize data creation and logging, reducing human error.

---

## 🗂️ Table of Contents

### 1. Entity Composition
* **[Entity Model](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/1.-Entity-Composition#rpgentitymodel):**  the core data component of the RPG Entity Framework.
* **[Entity Builder](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/1.-Entity-Composition#rpgentitybuilder):** implements the Builder creational design pattern to facilitate the fluid and safe construction of RPGEntityModel instances.

### 2. Fundamentals & Definitions
* **[Definitions](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/3.-Definitions):** The backbone of the framework. Learn about `RPGDefinition` and how ScriptableObjects decouple data from code.
* **[Databases](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/2.-Fundamentals#databases):** Global access and indexing via `RPGEntityDatabase` and `TagDatabase`.

### 3. Combat & Ability Systems
* **[Ability System](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/4.-Combat-&-Ability-Systems):** Master blueprints for active/passive skills, costs, and execution types.
* **[Condition System](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/4.-Combat-&-Ability-Systems#conditionsystem-conditions):** Logical validators (Attribute, Proximity, Chance) to trigger effects.
* **[Inhibitor System (CC)](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/4.-Combat-&-Ability-Systems#inhibitorsystem-inhibitors-and-cc):** Managing Crowd Control (Stun, Silence, Root) and action blocking.
* **[Damage System](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/4.-Combat-&-Ability-Systems#damagesystem-damage-types-and-mitigation):** Mitigation formulas, Piercing, and True Damage logic.

### 4. Runtime Components
* **[RPGEntityManager](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/5.-Components-(Runtime-API)#-rpgentitymanager):** The "brain" component managing live stats, level-ups, and event hooks.
* **[RPGAbilityProcessor](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/5.-Components-(Runtime-API)#%EF%B8%8F-rpgabilityprocessor):** The real-time execution engine for combat and passive auras.
* **[Weapon & Hit Detection](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/5.-Components-(Runtime-API)#%EF%B8%8F-rpgweapon--rpghitlink):** Connecting physical colliders (`RPGHitLink`) to the ability logic.

### 5. Editor Tools & Workflow
* **[Entity Manager Window](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/6.-Editor-Tools-(Workflow-Efficiency)#%EF%B8%8F-rpg-database-window-entity-manager):** Centralized dashboard for creating and editing all RPG assets.
* **[Test Builder Tool](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/6.-Editor-Tools-(Workflow-Efficiency)#-test-builder-window-simulation-tool):** Real-time simulation of level progression and stat balancing.
* **[Tag Manager & Selector](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/6.-Editor-Tools-(Workflow-Efficiency)#tag-system-tools):** Organizing hierarchical tags and safe inspector assignment.

---

## 📑 Glossary of Terms

| Term | Definition |
| :--- | :--- |
| **Attribute** | A base numerical value (e.g., Strength, Intelligence) that defines an entity's core potential and scales other effects. |
| **Stat** | A dynamic value (e.g., Health, Mana) calculated from attributes and level curves. It has a current and a maximum value. |
| **Inhibitor** | A status effect (Crowd Control) that restricts specific actions like moving, attacking, or casting. |
| **Condition** | A logical validator used to determine if an ability can be cast or if a passive effect should trigger. |
| **Tag** | A hierarchical string identifier (e.g., `Element.Fire`) used to categorize and filter effects or statistics. |
| **Definition** | A `ScriptableObject` asset that serves as a persistent data template for game elements. |
| **Recovery Time** | A "lock" period during an animation where the entity cannot be interrupted or start a new action. |

---

## 🚀 Quick Start
Check the **[Editor Tools](https://github.com/Jisas/RPGEntityFramework-Documentation/wiki/6.-Editor-Tools-(Workflow-Efficiency))** section to learn how to create your first Attribute and Race.