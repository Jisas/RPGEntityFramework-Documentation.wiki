El framework utiliza un sistema basado en `ScriptableObject` y la carpeta `Resources` para centralizar todos los datos del juego, permitiendo un acceso global rápido desde cualquier punto del código.

---

### 🗂️ RPGEntityDatabase

Es el repositorio central de todas las definiciones de tu RPG. Su función principal es indexar cada `Race`, `Class`, `Ability`, etc., para que el sistema pueda encontrarlas mediante su ID único.

#### Características Principales
* **Singleton de Recursos:** Se accede a ella mediante `RPGEntityDatabase.Instance`, la cual busca automáticamente el asset en `Resources/Data/EntityDatabase`.
* **Indexación Automática:** Al inicializarse, crea un diccionario (`_idLookup`) que mapea los IDs de tipo `string` a sus respectivos objetos `RPGDefinition`.
* **Búsqueda Genérica:** Expone el método `GetDefinitionById<T>(string id)`, permitiendo obtener cualquier definición de forma segura (Type-safe).

#### Listas Contenidas
Contiene colecciones de todos los elementos clave del sistema:
* Razas y Sub-razas.
* Clases y Sub-clases.
* Atributos y Estadísticas (Stats).
* Tipos de Daño, Habilidades, Condiciones e Inhibidores.
* Presets de Entidades.

---

### 🏷️ TagDatabase

Esta base de datos gestiona el sistema de etiquetas (Tags) personalizadas del framework. Se utiliza para categorizar estadísticas o efectos (por ejemplo: `Defense.Physical`, `Element.Fire`).

#### ¿Para qué sirve?
* **Centralización de Strings:** Evita errores de escritura (typos) al tener una lista maestra de etiquetas válidas.
* **Acceso Global:** Al igual que la base de datos de entidades, funciona como un Singleton que carga el asset desde `Resources/Data/TagDatabase`.
* **Validación:** El método `FindTag(string tag)` permite verificar si una cadena de texto existe dentro del sistema de etiquetas definido por el desarrollador.

#### Uso en el Inspector
Se complementa con el `TagSelector` (usado en componentes como `StandardDamageDefinition`), permitiendo que el diseñador elija etiquetas desde un menú desplegable en lugar de escribirlas manualmente.

---

### ⚙️ Notas de Configuración
Para que estas bases de datos funcionen correctamente, asegúrate de cumplir con la estructura de carpetas requerida:
1. Crear una carpeta llamada `Resources` en tu proyecto.
2. Dentro, crear una carpeta `Data`.
3. Los assets deben llamarse exactamente **EntityDatabase** y **TagDatabase** respectivamente.

> [!IMPORTANT]
> El framework viene con ambas bases de datos ya creadas y configuradas con todos los elementos integrados, podrias moverlo a tu carpeta `Assets` con la estructura descrita anteriormente para no sobre escribirla al actualizar el framework.

> [!IMPORTANT]
> Pronto se agregara un funcionalidad para migrar la base de datos desde la herramienta del editor, para ver toda la documentacion relacionada con las herramientas de editor ve [aqui]().