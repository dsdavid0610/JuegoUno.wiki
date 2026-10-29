## Requerimientos
| Código | Descripción | Usuario Funcional | 
| - | - | - |
| Rq 01 | El sistema permite ingresar el nombre del jugador para comenzar una partida contra tres robots controlados por la computadora| @Vinni |
| Rq 02 | Al comenzara la partida, el sistema prepara un mazo y reparte siete cartas a cada participante | @Vinni |
| Rq 03 | El jugador puede ver las cartas que tiene en su mano y la carta que está sobre la mesa para saber cuáles puede jugar| @Vinni |
| Rq 04 | El sistema comprueba si una carta se puede jugar teniendo en cuenta el color o el número de la carta en la mesa, así como las reglas de los comodines, si la carta que pone no es valida, le aparece un mensaje de "error" | @Vinni |
| Rq 05 | El sistema aplica los efectos de las cartas especiales, como Salta, Reserva, +2, +4 y Cambio de color, respetando las reglas implementadas para las penalizaciones acumuladas | @Vinni |
| Rq 06 | El sistema permite robar cartas cuando sea necesario y controla los turnos, indicando qué participante debe jugar en cada momento| @Vinni |
| Rq 07 | Cuando al jugador le quede una sola carta debe anunciar haciéndole click en ¡UNO!. Si no lo hace a tiempo, el sistema le aplica una penalización de dos cartas| @Vinni |
| Rq 08 | Los tres robots pueden elegir las cartas que van a jugar y los colores que van a utilizar | @Vinni |
| Rq 09 | Al finalizar una ronda, el sistema determina quién ganó, calcula los puntos correspondientes y acumula el puntaje hasta que un participante alcance o supere los 250 puntos | @Vinni |
| Rq 10 | El sistema permite guardar y consultar la información de los jugadores y las partidas mediante DAO, y utiliza DTO para cambiar datos entre la lógica del juego y la interfaz gráfica| @Vinni |