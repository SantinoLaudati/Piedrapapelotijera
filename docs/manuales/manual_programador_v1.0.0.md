---
tipo: manual
kicker: Manual del Programador
titulo: Piedra, Papel o Tijera
subtitulo: Actividad 7 – Persistencia de datos con struct + fstream
proyecto: Piedrapapelotijera
actividad: Actividad 7 – LPR 2026
version: v1.0.0
salida: manual_programador_v1.0.0.pdf
---

**Autor:** Santino Laudati – 5.º 3.ª · Cuenta de GitHub: [SantinoLaudati](https://github.com/SantinoLaudati)

# 1. Propósito del documento

Documenta la arquitectura del juego **Piedra, Papel o Tijera** con persistencia en disco en `data/historial_partidas.txt`.

# 2. Modelo de datos

```cpp
struct Partida {
    int idPartida;
    string jugador;
    string eleccionJugador;
    string eleccionIA;
    string resultado;
};
const string RUTA_HISTORIAL = "data/historial_partidas.txt";
```

# 3. Funciones principales

| Función | Responsabilidad |
|---|---|
| `jugarPartida(int& contadorID)` | Solicita nombre (`cin.ignore()` + `getline`), valida jugada (1–3), genera jugada aleatoria de IA, evalúa el ganador y llama a `guardarEnDisco()`. |
| `guardarEnDisco(const Partida& p)` | Abre `ofstream` con `ios::app` y escribe un registro CSV en `data/historial_partidas.txt`. |
| `leerHistorialDisco()` | Abre `ifstream` y recorre cada línea separada por comas para mostrar el historial completo. |
| `contarPartidasEnDisco()` | Cuenta las partidas existentes para continuar la numeración correlativa entre sesiones. |
| `limpiarEntrada()` | Recupera el flujo `cin` ante ingresos no numéricos. |

# 4. Compilación y ejecución

```powershell
g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe
.\src\piedrapapelotijera.exe
```

Ejecutar desde la raíz del repositorio para que la ruta relativa `data/historial_partidas.txt` resuelva correctamente.