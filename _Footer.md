# Propuesta de tema

## Laboratorio y Programación – 6to año  
**Videojuego de plataformas**

---

## Integrantes del grupo de trabajo

- **Dylan Gonzalez** – [dylang.deg@gmail.com](mailto:dylang.deg@gmail.com)  
- **Mauro Paz** – [pazmauro2006@gmail.com](mailto:pazmauro2006@gmail.com)  
- **Gael Rechusky** - [gaeleitan@gmail.com](mailto:gaeleitan@gmail.com) 

---

## Tabla de contenidos

1. [Introducción](#1-introducción)  
2. [Objetivos](#2-objetivos)  
3. [Alcance](#3-alcance)  
4. [Descripción de la propuesta](#4-descripción-de-la-propuesta)  
5. [Aportes](#5-aportes)  
6. [Aprobación](#6-aprobación)

---

## 1. Introducción

El proyecto **Virus Run** consiste en el desarrollo de un videojuego 2D tipo *Endless Runner* con modalidad multijugador en línea.  
En este juego, los participantes asumen el rol de virus digitales que recorren una red informática, enfrentándose a distintos obstáculos y utilizando *power-ups* para sobrevivir el mayor tiempo posible.  

El desafío principal radica en la competencia en tiempo real entre jugadores, lo que requiere coordinación, estrategia y rapidez de reacción.  
Además de ofrecer una experiencia divertida y dinámica, el proyecto busca aplicar conocimientos de programación, redes y diseño de videojuegos, fomentando el trabajo colaborativo y el aprendizaje práctico de nuevas herramientas tecnológicas.

---

## 2. Objetivos

### Objetivo General

Desarrollar un videojuego 2D tipo **Endless Runner** con funcionalidad multijugador online en tiempo real, que permita a los jugadores competir como virus digitales a través de una red informática, utilizando el protocolo UDP para la transmisión de datos.

### Objetivos Específicos

1. Diseñar e implementar una jugabilidad fluida con mecánicas básicas como salto y esquiva.  
2. Crear un entorno visual con estilo pixel art y efectos que simulen un sistema digital.  
3. Implementar comunicación con protocolo UDP para sincronización en tiempo real.  
4. Desarrollar un sistema de power-ups y obstáculos desafiantes.  
5. Crear una interfaz de usuario simple e intuitiva para conexión e inicio de partidas.  
6. Permitir la ejecución tanto en PC como en navegador web (eventualmente).

---

## 3. Alcance

### El proyecto incluirá:

- Desarrollo de un videojuego 2D tipo **Endless Runner multijugador**.  
- Conexión en red usando **UDP** para partidas en tiempo real.  
- Jugabilidad básica: desplazamiento automático, salto, esquiva.  
- Obstáculos dinámicos y dificultad progresiva.  
- Sistema de power-ups (velocidad, trampas, escudos, etc.).  
- Interfaz gráfica (menú, usuario, conexión).  
- Sincronización básica entre jugadores.  
- Ejecución en PC (Windows/Linux/Mac).  
- Modo práctica sin conexión.

### El proyecto no incluirá:

- Soporte para más de 4 jugadores por partida en la versión inicial.  
- Modo historia, cinemáticas, o niveles.  
- IA avanzada para enemigos.  
- Sistema de base de datos para estadísticas.  
- Soporte móvil o navegador (podría agregarse a futuro).

---

## 4. Descripción de la propuesta

### Tácticas de trabajo

- Todos participarán de todas las áreas para fomentar el aprendizaje.
- Colaboración en pruebas, ajustes y mejoras.

### Herramientas de desarrollo y comunicación

- **IDE:** Eclipse o IntelliJ + LibGDX  
- **Diseño visual:** Piskel (pixel art)  
- **Comunicación:** WhatsApp + Discord  
- **Control de versiones:** GitHub + Trello

### Metodología

- Desarrollo iterativo con entregas parciales.  
- Reuniones semanales para revisar avances, asignar tareas y corregir errores.

### Pruebas y validación

- Testeo individual por funcionalidad.  
- Partidas multijugador en red local.  
- Prueba completa antes de la entrega.

### Backups

- Copias semanales en GitHub.

### Tema a investigar

- **LibGDX:** Arquitectura, gráficos 2D, eventos.  
- **Tiled:** Creación de mapas 2D e integración.  
- **Animaciones:** Gestión dentro del juego.  
- **Audio:** Sonidos y música en LibGDX.  
- **Git:** Control de versiones y colaboración.

---
[Imagen ilustrativa](https://cloudfront-eu-central-1.images.arcpublishing.com/diarioas/RJMC7L7WNVLELB73QQBZI7SZHY.jpg)

[Imagen ilustrativa](https://fotografias-neox.atresmedia.com/clipping/cmsimages01/2019/04/09/CCB57D8D-262F-40AD-BDC1-63B825EE7D66/default.jpg)

---
## 5. Aportes

### Mecánicas de Juego – *Virus Run*

#### Carrera Infinita (Endless Runner)

- Virus digitales corren por una red informática en movimiento.  
- El escenario avanza automáticamente.  
- Esquivar, recolectar y sobrevivir el mayor tiempo posible.

#### Power-ups y Sabotajes

- **Turbo de velocidad**  
- **Cortafuegos** para bloquear rivales  
- **Errores de sistema** para invertir controles  
- Agrega estrategia y competencia entre jugadores.

#### Multijugador Online en Tiempo Real

- Juego sincronizado con **UDP**.  
- Animaciones de posición, power-ups y colisiones en tiempo real.

#### Supervivencia Competitiva

- El último virus en pie gana.  
- Se evita obstáculos, errores del sistema, sabotajes, etc.

### Sistema de Clasificación

- Puntos por **tiempo sobrevivido**  
- Ranking global y semanal

### Controles

- Corre automáticamente  
- **Salto:** W  
- **Agacharse/esquivar:** S

### Sistema de puntuación

- +1 punto por cada segundo vivo  
- +5 por cada power-up  
- +10 por cada sabotaje exitoso

### Diseño de niveles/obstáculos

#### Tipos de obstáculos:

- **Cortafuegos:** Obstáculos fijos  
- **Bugs errantes:** Obstáculos móviles  
- **Trampas de datos corruptos:** Ralentizan al jugador

#### Generación progresiva:

- Velocidad aumenta con el tiempo.  
- Obstáculos más frecuentes y complejos.

---

## 6. Aprobación

Firma:  
Aclaración:  
Fecha:  

---

