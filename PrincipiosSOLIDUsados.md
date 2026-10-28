### ¿Cuántos principios SOLID usamos?
Utilizamos 3 de los 5 prinicipios SOLID, los cuáles son los siguientes:
| Principio | Cómo se aplica |
| - | - |
| S - Responsaibilidad única | Las clases tienen responsabilidades diferenciadas: Carta representa una carta, Mazo administra el conjunto de cartas, Jugador gestiona la información y las acciones del jugador, JuegoUno contiene la lógica del juego y las clases DAO se encargan de la persistencia de los datos. Por su parte, VentanaUno gestiona la interfaz gráfica. |
| O - Abierto/Cerrado | El diseño permite ampliar el comportamiento del juego mediante nuevas implementaciones de estrategias de robot, sin necesidad de modificar directamente la lógica principal existente. Esto facilita la incorporación de nuevas funcionalidades y reduce el impacto de los cambios. |
| D - Inversión de dependencias | La lógica del servicio de partidas depende de abstracciones, como JugadorDAO, PartidaDAO y EstrategiaRobot, en lugar de depender directamente de implementaciones concretas. Estas dependencias pueden proporcionarse mediante el constructor, lo que facilita el mantenimiento, las pruebas y la sustitución de implementaciones. |
