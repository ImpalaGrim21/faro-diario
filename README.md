# Faro Diario — Prototipo jugable

Puzzle diario de enrutado de luz: coloca espejos en la rejilla para guiar el rayo del
**faro** hasta el **barco**. Resuelve con el mínimo de espejos para maximizar tus **Lúmenes**.

▶️ **Jugar:** abre la página de GitHub Pages de este repo (o abre `index.html` en cualquier navegador).

## Cómo jugar
- **Click / tap en una celda** → coloca espejo `/` → otra vez → rota a `\` → otra vez → quita
- **Celdas grises rayadas = paredes** (no pasa la luz)
- **Reiniciar** limpia el tablero · **Siguiente faro →** avanza de nivel al resolver
- **Lúmenes** = `1000 × par / espejos_usados` — el óptimo puntúa ≥1000

## Nota
Prototipo desechable para validar la mecánica y la progresión. No es el juego final.
5 niveles hechos a mano; el par de cada uno lo calcula un solver embebido al cargar.

- `index.html` — versión v2 (5 niveles, Lúmenes, paredes)
- `v1.html` — versión v1 original (concepto validado, un solo tablero)
