# RPG Entity Framework - Documentación

## Descripción del Framework y Utilidad

El RPG Entity Framework es una solución arquitectónica modular y altamente escalable diseñada específicamente para el motor Unity. Su objetivo principal es resolver la complejidad inherente al desarrollo de juegos de rol (RPG), proporcionando un ecosistema robusto para la creación, gestión y evolución de entidades complejas (personajes, enemigos, NPCs).

Este framework destaca por su enfoque basado en datos (Data-Driven Design) y una estricta separación de responsabilidades. Al desacoplar la definición de los datos (ScriptableObjects), la lógica de ejecución en tiempo real (MonoBehaviours como Managers y Processors) y el proceso de ensamblaje (Patrón Builder), garantiza un código limpio, mantenible y escalable.

### Utilidad Principal:
Gestión Jerárquica de Entidades: Permite la composición profunda de personajes mediante la suma de Razas, Subrazas, Clases y Subclases.
Sistema de Atributos y Estadísticas: Automatiza el cálculo matemático de estadísticas basándose en atributos base y curvas de progresión por nivel.
Procesamiento de Habilidades: Centraliza la ejecución, tiempos de carga (cast/charge), enfriamiento (cooldowns) e interrupciones de habilidades.
Flujo de Trabajo Automatizado: Incluye herramientas de editor personalizadas (Custom Editor Windows) que optimizan la creación y registro de datos, reduciendo el error humano y acelerando la iteración de diseño.

