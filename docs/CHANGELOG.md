# Changelog – Piedrapapelotijera

Todos los cambios importantes de este proyecto se documentan en este archivo.
El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

## [1.0.0] - 2026-10-16

### Agregado
- Juego de Piedra, Papel o Tijera contra la IA con menú de tres opciones.
- Estructura `Partida` y persistencia en `data/historial_partidas.txt` con `ofstream` en modo `ios::app`.
- Lectura secuencial del historial con `ifstream` delimitada por comas.
- `contarPartidasEnDisco()` para continuar la numeración de ID entre sesiones.
- `limpiarEntrada()` y validación de jugada (1, 2 o 3).
- Documentación: informe APA v7, manual del programador, manual del usuario, README.

### Cambiado
- Ruta del archivo persistente a `data/historial_partidas.txt` según la estructura del repositorio.

## [0.1.0] - 2026-10-08

### Agregado
- Estructura inicial del repositorio, `.gitattributes`, `.gitignore` y `LICENSE`.