---
tipo: manual
kicker: Manual del Usuario
titulo: Piedra, Papel o Tijera
subtitulo: Guía para jugar y consultar el historial
proyecto: Piedrapapelotijera
actividad: Actividad 7 – LPR 2026
version: v1.0.0
salida: manual_usuario_v1.0.0.pdf
---

**Autor:** Santino Laudati – 5.º 3.ª · Cuenta de GitHub: [SantinoLaudati](https://github.com/SantinoLaudati)

# 1. Presentación

**Piedra, Papel o Tijera** es un juego de consola contra la computadora donde cada partida queda guardada de forma permanente en el archivo `data/historial_partidas.txt`.

# 2. Cómo iniciar

1. Abrir la carpeta `Piedrapapelotijera` en VS Code y abrir la terminal (`Ctrl + Ñ`).
2. Compilar: `g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe`
3. Ejecutar: `.\src\piedrapapelotijera.exe`

# 3. Opciones del menú

- **1. Jugar Partida:** Ingresá tu nombre (sin comas) y elegí `1` (Piedra), `2` (Papel) o `3` (Tijera). La partida se guarda automáticamente en disco.
- **2. Ver Historial:** Muestra todas las partidas guardadas en sesiones anteriores y el total de registros.
- **3. Salir del Sistema:** Cierra la aplicación manteniendo los datos resguardados.