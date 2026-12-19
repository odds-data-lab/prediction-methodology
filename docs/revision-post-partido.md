# Revisión post-partido

El pronóstico no termina cuando empieza el partido. Termina cuando
reviso qué pasó y por qué.

## Registro antes del partido

Cada pronóstico queda guardado antes del inicio con: partido,
mercado, momio tomado, mi probabilidad, probabilidad del mercado
sin margen, edge y los factores que pesaron. Sin registro previo,
la memoria acomoda la historia a favor de uno. Con registro, no
hay dónde esconderse.

## Qué anoto después

- Resultado y si el pronóstico acertó, incluyendo medias
  victorias/derrotas en hándicap asiático de cuarto de gol.
- Momio de cierre: el precio justo antes del inicio. Comparar mi
  momio contra el de cierre (CLV) dice si tomé buen precio,
  independientemente de si ese partido se ganó o se perdió.
- Calibración: si digo 60% muchas veces, ¿pasa cerca del 60%?
  Eso se mide con Brier score sobre la muestra, no con un partido.

## Clasificación del error

Cuando un pronóstico falla, lo clasifico en una de cinco causas:

1. Factor no visto: una baja o regreso que no detecté.
2. Peso equivocado: vi el factor, le di importancia de más o de menos.
3. Lectura del mercado: el precio ya sabía algo que yo no.
4. Imprevisto en cancha: expulsión temprana, lesión en el partido,
   algo que no se puede prever razonablemente.
5. Varianza: el análisis estaba bien y el resultado fue el otro
   lado de la probabilidad. Pasa, y no hay que "corregir" nada.

El orden importa: primero busco factor no visto, al final acepto
varianza. Declarar varianza demasiado rápido es la forma elegante
de no aprender.

## Cuándo cambio una regla

Nunca por un partido. Los ajustes de pesos o umbrales se hacen
con 25 o más pronósticos liquidados, de un cambio a la vez, y
quedan anotados con fecha y motivo. Se premia o se castiga la
estrategia, no el modelo ni el ánimo del día.

Si el CLV acumulado se mantiene negativo con muestra suficiente,
se deja de publicar recomendaciones y se vuelve a revisar el
método. Publicar picks sin ventaja medida es publicidad, no
análisis.
