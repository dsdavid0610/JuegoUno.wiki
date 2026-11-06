### Pruebas - Tests

Establecimos 14 pruebas - tests funcionales para comprobar y verificar el funcionamiento del Juego Uno.

1. VentanaUnoTest

Comprueba que la ventana principal permita iniciar y desarrollar partidas, ejecutar los turnos de los robots, identificar ganadores y regresar al menú

<p><a href="https://github.com/user-attachments/assets/365db4c4-0149-4e09-ae19-80e58f8356f1">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/365db4c4-0149-4e09-ae19-80e58f8356f1">
<img src="https://github.com/user-attachments/assets/365db4c4-0149-4e09-ae19-80e58f8356f1" width="100%" />
</a>

2. PartidaDAOArchivoTest

Verifica que las partidas puedan guardarse y recuperarse desde archivos, conservando su información y manejando correctamente los posibles errores de lectura

<p><a href="https://github.com/user-attachments/assets/a79ccda0-c195-41b8-bd0c-5043e61eb518">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/a79ccda0-c195-41b8-bd0c-5043e61eb518">
<img src="https://github.com/user-attachments/assets/a79ccda0-c195-41b8-bd0c-5043e61eb518" width="100%" />
</a>

3. PartidaDAOMemoriaTest

Comprueba que el historial en memoria permita guardar, buscar, actualizar y eliminar partidas evitando registros inválidos o repetidos

<p><a href="https://github.com/user-attachments/assets/34eb8c4f-24e1-4763-9af7-4ec21178ac6f">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/34eb8c4f-24e1-4763-9af7-4ec21178ac6f">
<img src="https://github.com/user-attachments/assets/34eb8c4f-24e1-4763-9af7-4ec21178ac6f" width="100%" />
</a>

4. DTOTest

Verifica que PartidaDTO y EstadisticasDTO almacenen y consulten correctamente la información de las partidas, los resultados y las estadísticas generales

<p><a href="https://github.com/user-attachments/assets/555c7345-3bfd-4254-a411-59bb2897b573">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/555c7345-3bfd-4254-a411-59bb2897b573">
<img src="https://github.com/user-attachments/assets/555c7345-3bfd-4254-a411-59bb2897b573" width="100%" />
</a>

5. CartaTest

Comprueba que las cartas se creen con colores y valores válidos, que se identifiquen correctamente las cartas especiales y que cada una tenga la puntuación correspondiente

<p><a href="https://github.com/user-attachments/assets/0c5cc3c9-07e8-42b7-943e-7cc7943faae8">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/0c5cc3c9-07e8-42b7-943e-7cc7943faae8">
<img src="https://github.com/user-attachments/assets/0c5cc3c9-07e8-42b7-943e-7cc7943faae8" width="100%" />
</a>

6. JuegoUnoTest

Verifica que la partida comience correctamente, que cada jugador reciba siete cartas y que se mantenga el total de 108 cartas durante el juego

<p><a href="https://github.com/user-attachments/assets/ff6f3a6f-acb2-4b3c-a363-1a53ecbc7a97">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/ff6f3a6f-acb2-4b3c-a363-1a53ecbc7a97">
<img src="https://github.com/user-attachments/assets/ff6f3a6f-acb2-4b3c-a363-1a53ecbc7a97" width="100%" />
</a>

7. JugadorTest

Verifica que los jugadores tengan nombres válidos, puedan agregar y retirar cartas. También reconoce cuándo ganan una ronda y administra sus puntos correctamente

<p><a href="https://github.com/user-attachments/assets/195f5884-fb51-44c5-b5a9-24e979c7530c">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/195f5884-fb51-44c5-b5a9-24e979c7530c">
<img src="https://github.com/user-attachments/assets/195f5884-fb51-44c5-b5a9-24e979c7530c" width="100%" />
</a>

8. MazoTest

Comprueba que el mazo tenga las 108 cartas del Uno con la cantidad correcta de cartas numéricas, especiales y comodines, respetando su distribución

<p><a href="https://github.com/user-attachments/assets/f911b940-a09b-4f33-b5fa-1c4f3d032c40">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/f911b940-a09b-4f33-b5fa-1c4f3d032c40">
<img src="https://github.com/user-attachments/assets/f911b940-a09b-4f33-b5fa-1c4f3d032c40" width="100%" />
</a>

9. RobotEstandarTest

Comprueba que los robots jueguen cartas válidas y de que roben cartas cuando no tengan opciones 

<p><a href="https://github.com/user-attachments/assets/6cb0afd5-60cc-4caf-933e-3925af3e3476">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/6cb0afd5-60cc-4caf-933e-3925af3e3476">
<img src="https://github.com/user-attachments/assets/6cb0afd5-60cc-4caf-933e-3925af3e3476" width="100%" />
</a>

10. SimulacionPartidaTest

Realiza dies zimulaciones de partidas contra robots para comprobar que las rondas finalicen correctamente, que se mantengan las 108 cartas y se asignen los puntos y ganadores correspondientes

<p><a href="https://github.com/user-attachments/assets/f6d7daa2-1ded-4816-a46e-dc96d4b4616a">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/f6d7daa2-1ded-4816-a46e-dc96d4b4616a">
<img src="https://github.com/user-attachments/assets/f6d7daa2-1ded-4816-a46e-dc96d4b4616a" width="100%" />
</a>

11. ServicioHistorialTest

Comprueba que el servicio registre correctamente las partidas terminadas, calcule las estadísticas y permita eliminar partidas o limpiar el historial

<p><a href="https://github.com/user-attachments/assets/c8164ae9-70ab-442b-87ca-78508e89fa9a">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/c8164ae9-70ab-442b-87ca-78508e89fa9a">
<img src="https://github.com/user-attachments/assets/c8164ae9-70ab-442b-87ca-78508e89fa9a" width="100%" />
</a>

12. DibujoCartasTest

Verifica que las cartas se dibujen correctamente, mostrando sus colores, números y símbolos especiales dentro de sus respectivos bordes

<p><a href="https://github.com/user-attachments/assets/54497e25-24ca-458d-a2c7-a728d1eb04af">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/54497e25-24ca-458d-a2c7-a728d1eb04af">
<img src="https://github.com/user-attachments/assets/54497e25-24ca-458d-a2c7-a728d1eb04af" width="100%" />
</a>

13. MenuPanelTest

Comprueba que el menú permita configurar la cantidad de robots, validar el nombre del jugador e iniciar correctamente una partida

<p><a href="https://github.com/user-attachments/assets/9254c147-5a5e-45dc-80bc-0227966e97c2">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/9254c147-5a5e-45dc-80bc-0227966e97c2">
<img src="https://github.com/user-attachments/assets/9254c147-5a5e-45dc-80bc-0227966e97c2" width="100%" />
</a>

14. TableroPanelTest

Verifica que el tablero funcione correctamente, permita realizar las acciones principales del juego y actualice la información durante la partida

<p><a href="https://github.com/user-attachments/assets/49a083f8-56d3-4eef-822c-f0d6cb8a4fd7">Abrir imagen en tamaño original</a></p>

<a href="https://github.com/user-attachments/assets/49a083f8-56d3-4eef-822c-f0d6cb8a4fd7">
<img src="https://github.com/user-attachments/assets/49a083f8-56d3-4eef-822c-f0d6cb8a4fd7" width="100%" />
</a>
