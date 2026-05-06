# Space-Ship-Survival
Space Ship Survival 🚀 Space Ship Survival es un juego de disparos espacial en 2D (Shoot 'em up) desarrollado enteramente con HTML5 Canvas y JavaScript Vanilla. Enfréntate a oleadas de enemigos, derrota a desafiantes jefes para avanzar de dificultad, recoge mejoras y compite por la puntuación más alta.
Todo el sonido del juego se genera de forma procedimental utilizando la Web Audio API, por lo que no requiere de archivos de audio externos.

🎮 Controles
Movimiento: Teclas W, A, S, D o las Flechas Direccionales.

Disparar: Tecla Espacio (Mantenla presionada para fuego continuo dependiendo de tu arma).

Reiniciar: Tecla Enter (Solo disponible en la pantalla de Game Over o Victoria).

Cerrar Menús: Tecla Esc.

Modo Debug (Ver hitboxes): Tecla Q o haciendo clic en la esquina superior derecha.

✨ Características Principales
Progresión Dinámica (Tiers): El juego cuenta con 4 niveles de dificultad (Fácil, Medio, Difícil, Extremo). La dificultad sube automáticamente tras derrotar al jefe del tier actual.

Combates contra Jefes: * Tier 1: Centinela (Patrón de movimiento en ondas).

Tier 2: Devastador (Movimiento de rebote con ráfagas triples).

Tier 3: Aniquilador (Persigue al jugador con ráfagas en abanico).

Final: Muerte Final (Jefe multifase con mecánicas de corazones).

Power-Ups: * 🛡 Escudo: Invulnerabilidad temporal.

🔥 Metralleta: Disminuye drásticamente el tiempo entre disparos.

✦ Triple: Dispara tres láseres a la vez en diferentes ángulos.

❤️ Vida Extra: Suma un punto a tu salud.

⚡ Turbo: Aumenta considerablemente la velocidad de la nave.

Sistema de Logros: 11 logros desbloqueables guardados en el localStorage de tu navegador, que premian tu número de bajas, puntuación y habilidades de supervivencia.

Tabla de Clasificación (Leaderboard): Guarda a los 5 mejores pilotos localmente. ¡Pon tu nombre cuando rompas un récord!

🛠️ Instalación y Uso
Este juego no tiene dependencias, librerías externas ni requiere de un servidor local para funcionar (salvo restricciones específicas de tu navegador con el almacenamiento local).

Descarga o clona este archivo.

Abre el archivo test space ship survival.html directamente en cualquier navegador web moderno (Chrome, Firefox, Edge, Safari).

¡Haz clic en el juego y pulsa Espacio para jugar!

🏗️ Tecnologías Utilizadas
HTML5 / CSS3: Estructura y maquetación de la interfaz de usuario (menús, HUD).

JavaScript (ES6): Lógica del juego, colisiones, sistema de partículas y renderizado mediante CanvasRenderingContext2D.

Web Audio API: Sintetizadores osciladores (square, sawtooth, sine) para generar los efectos de sonido de disparos, explosiones y alarmas en tiempo real.
