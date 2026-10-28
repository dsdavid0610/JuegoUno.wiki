### ¿Cuántos principios SOLID usamos?
Utilizamos 3 de los 5 prinicipios SOLID, los cuáles son los siguientes:
| Principio | Cómo se aplica |
| - | - |
| S - Responsaibilidad única | Carta conoce sus reglas, Mazo solo gestiona cartas, Jugador solo su mano, JuegoUno las reglas de la partida, el DAO solo persistencia y VentanaUno solo la interfaz |
| O - Abierto/Cerrado | Se pueden agregar nuevas estrategias de robot creando clases nuevas, sin modificar las existentes |
| D - Inversión de dependencias | PartidaService depende de las interfaces JugadorDAO, PartidaDAO y EstrategiaRobot, no de clases concretas. Las implementaciones se le entregan por el constructor |

