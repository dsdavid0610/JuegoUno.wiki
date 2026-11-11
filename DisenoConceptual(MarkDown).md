## Diagrama de clases (MarkDown) — Juego UNO


```mermaid
classDiagram
direction LR

namespace controlador {
    class VentanaUno {
        -JuegoUNO juego
        -JTextField[] campos
        -JLabel[] etiquetas
        -JPanel panelMano
        -JTextArea historial
        -JLabel lblVidas
        -JLabel lblTurno
        -JLabel lblMazo
        -int cantidadJugadoresVisibles
        -ServicioHistorial historial
        -EstrategiaRobot estrategia
        -TemporizadorRobot temporizador
        -MenuPanel menu
        -TableroPanel tablero
        +VentanaUno()
        +arrancar(String[] args) void
        +jugar(Carta carta) void
        +robar() void
        +decirUno() void
        +botonFin() void
        +jugarTurnoRobot() void
        +guardarHistorial() void
    }
}

namespace vista {
    class MenuPanel {
        -Inicio inicio
        -JTextField campoNombre
        -JLabel lblError
        -int cantidadRobots
        +preparar() void
        +mostrarError(String mensaje) void
        +cambiarRobots(int cantidad) void
        +arrancar() void
    }

    class TableroPanel {
        -JuegoUNO juego
        -Acciones acciones
        -Jugador humano
        -List~Carta~ cartasMano
        +reiniciarVista() void
        +esTurnoHumano() boolean
        +actualizar() void
        +mostrarToast(String mensaje, boolean error) void
    }

    class DibujoCartas {
        +DibujoCarta() void
        +DibujarCarta(int num, String color, String tipo) void
    }

    class InicioMenuPanel {
        <<interface>>
        +iniciar(String nombreHumano, int cantidadRobots) void
    }

    class AccionesTableroPanel {
        <<interface>>
        +jugar(Carta carta) void
        +robar() void
        +decirUno() void
        +botonFin() void
        +volverMenu() void
    }
}

namespace modelo {
    class JuegoUNO {
        -Mazo mazo
        -List~Jugador~ jugadores
        -List~Carta~ pila
        -int turno
        -boolean sentidoHorario
        -boolean rondaIniciada
        -boolean rondaTerminada
        -boolean unoPendiente
        -Jugador jugadorQueDebeDecirUno
        -boolean penalizacionPorUno
        -Jugador jugadorPenalizadoUno
        -int puntosGanador
        -int numeroRonda
        -Jugador ganadorPartida
        -String colorActual
        -boolean colorPendiente
        -int penalizacionAcumulada
        +JuegoUNO()
        +agregarJugador(String nombre) void
        +limpiarJugadores() void
        +getJugadores() List~Jugador~
        +cantidadJugadores() int
        +iniciarJuego() void
        +nuevaRonda() void
        +jugarCarta(Carta carta) void
        +robarCarta() Carta
        +decirUno() void
        +cambiarColor(String color) void
        +getJugadorActual() Jugador
        +getCartaSuperior() Carta
        +getColorActual() String
        +hayColorPendiente() boolean
        +hayUnoPendiente() boolean
        +getJugadorQueDebeDecirUno() Jugador
        +huboPenalizacionUno() boolean
        +getJugadorPenalizadoUno() Jugador
        +hayGanador() boolean
        +getGanador() Jugador
        +getGanadorPartida() Jugador
        +getPuntosGanadorRonda() int
        +getNumeroRonda() int
        +cartasEnMazo() int
        +cartasEnPila() int
        +getPenalizacionAcumulada() int
        +puedeContinuarPenalizacion() boolean
    }

    class Jugador {
        -String nombre
        -List~Carta~ mano
        -int puntos
        +Jugador(String nombre)
        +obtenerNombre() String
        +obtenerMano() List~Carta~
        +obtenerPuntos() int
        +agregarCarta(Carta carta) void
        +robarCarta(Carta carta) void
        +eliminarCarta(Carta carta) void
        +tieneCarta(Carta carta) boolean
        +cantidadCartas() int
        +gano() boolean
        +limpiarMano() void
        +sumarPuntos(int cantidad) void
        +reiniciarPuntos() void
        +puedeJugar(Carta carta) boolean
        +puedeJugar(Carta carta, String colorActual) boolean
        +tieneCartaDeColor(String color) boolean
        +calcularPuntosMano() int
        +toString() String
    }

    class Carta {
        -String color
        -String valor
        +Carta(String color, String valor)
        +obtenerColor() String
        +obtenerValor() String
        +esSalto() boolean
        +esReversa() boolean
        +esMasDos() boolean
        +esMasCuatro() boolean
        +esCambioColor() boolean
        +esComodin() boolean
        +esEspecial() boolean
        +puntos() int
        +sePuedeJugarSobre(Carta cartaSuperior) boolean
        +sePuedeJugarSobre(Carta cartaSuperior, String colorActual) boolean
        +toString() String
    }

    class RobotEstandar {
        -List~String~ colores
        -Random azar
        +elegirCarta(JuegoUNO juego, Jugador robot) Optional~Carta~
        +elegirColor(Jugador robot) String
    }

    class EstrategiaRobot {
        <<interface>>
        +elegirCarta(JuegoUNO juego, Jugador robot) Optional~Carta~
        +elegirColor(Jugador robot) String
    }

    class ColorCarta {
        <<enumeration>>
        ROJO
        AMARILLO
        VERDE
        AZUL
        CAMBIO_COLOR
    }

    class TipoCarta {
        <<enumeration>>
        NUMERO
        REVERSA
        SALTO
        MAS_DOS
        MAS_CUATRO
        CAMBIO_COLOR
    }
}

namespace servicio {
    class ServicioHistorial {
        -PartidaDAO dao
        -JLabel lblError
        -int cantidadRobots
        +ServicioHistorial(PartidaDAO dao)
        +registrarPartida(JuegoUNO juego) PartidaDTO
        +listar() List~PartidaDTO~
        +estadisticas() EstadisticasDTO
        +borrar(int id) boolean
        +limpiar() void
    }
}

namespace dao {
    class PartidaDAOMemoria {
        -List~PartidaDTO~ datos
        +operaciones(ServicioHistorial servicio) void
    }

    class PartidaDAOArchivo {
        -String separador
        -String archivo
        -PartidaDAOMemoria memoria
        -int cantidadRobots
        +PartidaDAOArchivo(String archivo)
        +operaciones(ServicioHistorial servicio) void
        +cargar() void
        +escribir() void
    }

    class PartidaDAO {
        <<interface>>
        +siguienteId() int
        +buscarPorJugador(String nombre) List~PartidaDTO~
    }

    class DAO {
        <<interface>>
        +guardar(Jugador jugador) void
        +buscarPorId(int id) Optional~Jugador~
        +listarTodos() List~Jugador~
        +actualizar(Jugador jugador) void
        +eliminar(int id) boolean
    }
}

namespace dto {
    class EstadisticasDTO {
        <<interface>>
        -int partidas
        -int victorias
        -int derrotas
        -double rondasPromedio
        +eliminar(int id) boolean
    }

    class PartidaDTO {
        <<interface>>
        -int id
        -LocalDate fecha
        -String nombreHumano
        -String nombreGanador
        -boolean ganoHumano
        -int puntosGanador
        -int rondas
    }
}

%% Relaciones del controlador
VentanaUno --> JuegoUNO
VentanaUno --> ServicioHistorial
VentanaUno --> EstrategiaRobot
VentanaUno --> MenuPanel
VentanaUno --> TableroPanel

%% Relaciones de la vista
MenuPanel ..|> InicioMenuPanel
TableroPanel ..|> AccionesTableroPanel
TableroPanel --> DibujoCartas
TableroPanel --> JuegoUNO

%% Relaciones del servicio
ServicioHistorial --> PartidaDAO
ServicioHistorial ..> PartidaDTO
ServicioHistorial ..> EstadisticasDTO

%% Relaciones DAO
PartidaDAO <|.. PartidaDAOMemoria
PartidaDAO <|.. PartidaDAOArchivo
PartidaDAOMemoria ..> PartidaDTO
PartidaDAOArchivo --> PartidaDAOMemoria
DAO ..> PartidaDTO

%% Relaciones del modelo
RobotEstandar ..|> EstrategiaRobot
JuegoUNO o-- Jugador
JuegoUNO o-- Carta
Jugador o-- Carta
Carta ..> ColorCarta
Carta ..> TipoCarta

%% Relaciones DTO
EstadisticasDTO -- PartidaDTO
```
