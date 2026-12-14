# Proyectos con Manim

Animaciones de física hechas con [Manim](https://www.manim.community/), la librería de animación matemática de 3Blue1Brown.

## Dos osciladores acoplados

![Dos osciladores acoplados](./img/osciladores.gif)

Dos masas unidas entre sí y a las paredes por resortes. La animación muestra el **batido**: la energía pasa de una masa a la otra con la frecuencia de modulación (ω₂ − ω₁)/2, donde ω₁ y ω₂ son las frecuencias de los modos normales. Las posiciones salen de la solución analítica y se actualizan con un `ValueTracker` de Manim.

```bash
cd "Dos osciladores acoplados"
uv run manim -pql main.py Osciladores
```

## Learning

Primeras pruebas con Manim: colores, texto, *updaters*, campos vectoriales y el renderer de OpenGL.

## Próximos

- Péndulo doble (la simulación con matplotlib ya existe; falta pasarla a Manim)
- Ángulos de Euler en 3D, interactivo, para ir cambiando φ, θ y ψ
