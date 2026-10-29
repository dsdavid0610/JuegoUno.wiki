# Diagrama de clases (MarkDown) — Juego UNO

```mermaid
classDiagram
direction LR

namespace controlador {
    class VentanaUno
}

namespace vista {
    class MenuPanel
    class TableroPanel
    class DibujoCartas
    class InicioMenuPanel {
        <<interface>>
    }
    class AccionesTableroPanel {
        <<interface>>
    }
}

namespace modelo {
    class JuegoUNO
    class Jugador
    class Carta
    class RobotEstandar
    class EstrategiaRobot {
        <<interface>>
    }
    class ColorCarta {
        <<enumeration>>
    }
    class TipoCarta {
        <<enumeration>>
    }
}

namespace servicio {
    class ServicioPartida
}

namespace dao {
    class PartidaDAO {
        <<interface>>
    }
    class PartidaDAOArchivo
    class PartidaDAOMemoria
    class DAO {
        <<interface>>
    }
}

namespace dto {
    class EstadisticasDTO {
        <<interface>>
    }
    class PartidaDTO {
        <<interface>>
    }
}

VentanaUno --> MenuPanel
VentanaUno --> TableroPanel
VentanaUno --> JuegoUNO
VentanaUno --> ServicioPartida

MenuPanel --> InicioMenuPanel
TableroPanel --> DibujoCartas
TableroPanel --> AccionesTableroPanel
TableroPanel --> JuegoUNO

ServicioPartida --> PartidaDAO
ServicioPartida --> PartidaDTO
ServicioPartida --> EstadisticasDTO

PartidaDAO <|.. PartidaDAOArchivo
PartidaDAO <|.. PartidaDAOMemoria

PartidaDAOArchivo ..> PartidaDTO
PartidaDAOMemoria ..> PartidaDTO
DAO ..> PartidaDTO

JuegoUNO o-- Jugador
JuegoUNO o-- Carta
Jugador o-- Carta

RobotEstandar ..|> EstrategiaRobot

Carta --> ColorCarta
Carta --> TipoCarta
```
