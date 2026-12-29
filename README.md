# Ahorcado

Juego del ahorcado hecho con **Vue 3**, **Vite**, **Vue Router** y **Quasar**.

![Pantalla de inicio](docs/inicio.png)

![Partida en curso](docs/juego.png)

## Funciones

- Seis categorías: animales, frutas, países, deportes, películas y ciencia
- Tres niveles de dificultad, con distinto número de intentos y tiempo límite:

  | Nivel | Intentos | Tiempo |
  | --- | --- | --- |
  | Fácil | 8 | 10 min |
  | Medio | 6 | 4 min |
  | Difícil | 5 | 2 min |

- En el nivel difícil no se marcan las letras ya usadas
- Tabla de récords por nivel, ordenada por tiempo y guardada en el navegador (`localStorage`)

## Cómo ejecutarlo

Necesitas [Node.js](https://nodejs.org/) instalado.

```bash
npm install
npm run dev
```

Para generar la versión de producción:

```bash
npm run build
```

## Qué practiqué

- Componentes reutilizables y `<script setup>`
- Navegación entre vistas y paso de datos por la URL con Vue Router
- Estado reactivo, propiedades computadas y temporizadores
