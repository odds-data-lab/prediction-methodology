# Metodología de pronósticos con datos

Publico aquí cómo analizo partidos de fútbol y NBA antes de publicar
cualquier pronóstico. No es un sistema para ganar dinero ni promete
resultados: es el registro de un método, con sus reglas y sus errores.

Trabajo sobre todo Liga MX, Premier League, LaLiga y NBA, en español
para audiencia de México y Latinoamérica. English summary:
[README.en.md](README.en.md).

## La idea en corto

1. Primero estimo una probabilidad. Después la comparo con el momio.
2. El momio incluye el margen de la casa. Sin quitar ese margen,
   cualquier comparación sale mal.
3. Si la diferencia entre mi probabilidad y la del mercado sin margen
   es pequeña, no hay pronóstico. A veces el análisis correcto es
   no jugar.

## Cómo elijo partidos

- Partidos de las próximas 48–72 horas con interés real de búsqueda
  y conversación (lo mido con datos de palabras clave, no a ojo).
- Mercados con liquidez: si el precio se mueve con cualquier apuesta,
  el dato no sirve.
- Horario que la audiencia pueda ver. Un partido a las 4 a.m. hora de
  Ciudad de México no le sirve a casi nadie.

Detalle: [docs/seleccion-de-partidos.md](docs/seleccion-de-partidos.md).

## Factores que reviso

Fútbol: fuerza de los equipos, xG reciente, bajas y regresos,
localía y viaje, calendario y motivación, enfrentamiento directo.
El regreso de un jugador clave baja mi confianza en el primer partido:
me pasó con Dončić en diciembre de 2026 y quedó registrado como error
(ver [examples/caso-doncic-regreso.md](examples/caso-doncic-regreso.md)).

NBA: los cuatro factores (tiro efectivo, pérdidas, rebote ofensivo,
tiros libres), ritmo, descanso y back-to-backs.

La tabla completa está en [docs/factores.md](docs/factores.md).

## La regla de la ventaja mínima

En esta etapa inicial, con pocos pronósticos liquidados, exijo que mi
probabilidad supere a la del mercado sin margen por al menos 5 puntos.
Con 25 o más pronósticos liquidados revisaré si bajo el umbral a 3.
Mientras tanto, toda conclusión se publica como "tendencia", no como
certeza. El cálculo está en
[docs/probabilidad-y-margen.md](docs/probabilidad-y-margen.md), y un
ejemplo real de fin de semana sin valor en
[examples/caso-fin-de-semana-sin-valor.md](examples/caso-fin-de-semana-sin-valor.md).

## Registro y revisión

Cada pronóstico queda registrado antes del partido con su probabilidad,
mercado y momio. Después del partido anoto el resultado, el momio de
cierre (CLV) y, si falló, la causa: factor no visto, peso equivocado,
lectura del mercado, imprevisto en cancha o simple varianza.
Las derrotas se publican igual que las victorias. El procedimiento:
[docs/revision-post-partido.md](docs/revision-post-partido.md).

## Qué no vas a encontrar aquí

- Picks garantizados ni promesas de ganancias.
- Códigos promocionales. Esto es metodología, no publicidad.
- Datos inventados. Si un número no tiene fuente, no se publica.

Contenido educativo para mayores de 18 años. Juega con responsabilidad.

Análisis y registro público: https://1xbetpicks.com/es/
Página principal (EN): https://1xbetpicks.com/
Videos: https://www.youtube.com/@1xbetpicks

## Temas que cubre este repositorio

Pronósticos de fútbol y NBA con datos, momios y cuotas explicadas,
hándicap asiático, over/under (más de 2.5 goles), probabilidad sin
margen (no-vig), valor esperado, CLV (closing line value), Liga MX,
Premier League, LaLiga y NBA. Método abierto: selección de partidos,
factores, registro previo al partido y revisión posterior, con las
derrotas publicadas igual que las victorias.
