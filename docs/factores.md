# Factores que reviso

## Fútbol

| Factor | Qué miro | Peso narrativo |
|---|---|---|
| Fuerza de los equipos | Rating tipo Elo y goles esperados (xG) de la temporada | Alto |
| Forma reciente | xG de los últimos partidos, no solo resultados | Medio |
| Bajas y regresos | Quién falta, quién vuelve y en qué posición | Medio |
| Localía y viaje | Ventaja de casa, distancia, cambio de horario | Medio-bajo |
| Calendario y motivación | Cansancio acumulado, qué se juega cada equipo | Medio-bajo |
| Enfrentamiento directo | Estilos que se anulan o se potencian | Bajo |

Los pesos son una guía para explicar el análisis, no parámetros de
un modelo que se sumen a mano. El modelo estima probabilidades con
goles esperados y fuerza relativa; los factores sirven para detectar
lo que el modelo no ve, sobre todo bajas y regresos.

### Bajas: agudas y crónicas

Una baja aguda (lesión de esta semana) mueve el precio y mi
estimación. Una baja crónica (fuera desde hace meses) ya está en
los números del equipo: contarla otra vez es cobrarla dos veces.

### El regreso de una estrella

Cuando un jugador clave vuelve tras lesión, bajo la confianza en
su primer partido. No sé si jugará minutos completos ni a qué
ritmo. Aprendí esto a la mala con Dončić en diciembre de 2026:
lo di por fuera, jugó, y el pronóstico se cayó. El caso completo
está en examples/caso-doncic-regreso.md.

## NBA

Trabajo con los cuatro factores, en ataque y defensa:

1. Porcentaje de tiro efectivo (eFG%).
2. Pérdidas por posesión.
3. Rebote ofensivo.
4. Tiros libres por intento de campo.

A eso agrego ritmo de juego, días de descanso y back-to-backs.
Un equipo en su tercer partido en cuatro noches no es el mismo
equipo, aunque la camiseta diga lo mismo. La fatiga se nota
primero en defensa y en el tiro de tres.

## Lo que no uso

- Rachas sin contexto ("viene ganando, va a ganar").
- Historial directo de hace tres temporadas con otros planteles.
- Rumores sin fuente. Si la baja no está confirmada por una
  fuente revisable, se marca como duda, no como hecho.
