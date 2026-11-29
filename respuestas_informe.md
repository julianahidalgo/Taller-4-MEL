# Taller 4 · Respuestas del informe (borrador)

Cada respuesta: máximo 150 palabras, empieza por lo que pide el bloque «Pregunta», con las cifras del cuaderno `taller4_yubarta.ipynb`.

## P1

La diferencia y el cociente bajan en temporada plena y la razón de momios sube. En temporada plena el hidrófono lleva el avistamiento de 83,5 % a 93,6 %: 10,1 puntos porcentuales y un cociente de 1,12. En el resto lo lleva de 58,1 % a 76,8 %: 18,8 puntos y un cociente de 1,32. La razón de momios es 2,90 en temporada plena y 2,39 en el resto: cerca del 100 % queda poco margen en probabilidad, pero los momios se disparan (de 5,06 a 14,69).

Como un sorteo decidió qué salidas llevaban el hidrófono, los dos grupos se parecen en lo demás (oleaje medio 1,01 y 1,00 m; 2,84 y 2,91 horas), incluso en lo que no se registra. Por eso estas diferencias son efecto del hidrófono. Si el capitán lo hubiera llevado los días de mar tranquilo, mezclarían el hidrófono con el clima.

## P2

A igualdad de las demás condiciones, el hidrófono multiplica los momios de avistamiento por 2,77 (IC 95 %: 1,92 a 4,00), y medio metro más de oleaje los multiplica por 0,35 (0,27 a 0,47). La lluvia no muestra efecto: su razón de momios, 1,24 (0,85 a 1,82), es compatible con 1.

«2,77 veces más probable» no describe ninguna de las dos salidas. En la A el hidrófono sube la probabilidad de 93,6 % a 97,6 %: 4,0 puntos (2,0 a 6,0), un cociente de 1,04. En la B la sube de 29,3 % a 53,4 %: 24,2 puntos (15,7 a 32,6), un cociente de 1,83. La razón de momios es 2,77 en ambas; el cambio en probabilidad depende de la salida.

Frase propuesta: «En días difíciles el hidrófono sube la probabilidad de ver ballenas de 29 % a 53 %; en días buenos, de 94 % a 98 %».

## P3

La gerencia alquila el hidrófono solo en las semanas 1 a 4 y 13 a 16. Allí el efecto promedio es de 19,4 puntos porcentuales (IC 95 %: 12,8 a 26,1), y el límite inferior supera 10. En las semanas 5 a 12 es de 9,2 puntos (5,6 a 12,9): ni la estimación llega a 10, porque sin hidrófono ya se avista la mayoría de las salidas. El remuestreo de 1000 réplicas da intervalos casi iguales (12,6 a 26,1 y 5,6 a 13,1).

Con el efecto promedio de todas las salidas, 14,3 puntos (9,3 a 19,2), el límite inferior queda bajo 10 y la gerencia no alquilaría en ninguna semana: perdería las ocho semanas en que el hidrófono sí se paga. Ese promedio mezcla un efecto que fuera de la temporada plena es el doble que dentro de ella.

*Figura sugerida: «Efecto promedio del hidrófono» (cuaderno, P3).*

## P4

La prueba contrasta si la razón de momios del hidrófono es igual en temporada plena y en el resto. No se rechaza: G = 0,11, 1 grado de libertad, p = 0,74. Con el producto, la razón es 3,04 (IC 95 %: 1,59 a 5,79) en temporada plena y 2,66 (1,71 a 4,13) en el resto: intervalos anchos que se solapan, sin mostrar diferencia ni probar que no exista.

No contradice la P3. Con igual razón de momios, el aumento en puntos depende de la probabilidad sin hidrófono: cerca del 100 % queda poco margen. Por eso el modelo sin producto ya da 9,2 puntos en temporada plena y 19,4 en el resto, y el modelo con producto, 10,0 y 18,7.

Decido con el modelo de P2: la prueba no justifica el parámetro adicional, el AIC sube de 791,4 a 793,3 y el modelo más simple pronostica con menos varianza.

## P5

Los pronósticos siguen el orden de las frecuencias, pero sobrestiman un poco: 78,7 % pronosticado en promedio frente a 75,1 % observado. La mayor brecha está en el quintil más bajo, 49,2 % frente a 40,0 % (error estándar de 5,2 puntos); en los demás no pasa de 4,5 puntos.

Con el corte 0,5 se acierta el 79,3 % de las salidas, frente al 75,1 % de pronosticar siempre avistamiento: solo 4,2 puntos más. Ese corte zarpa en 81 de las 112 salidas sin avistamiento. Los aciertos pesan igual dos errores que en la decisión 2 cuestan distinto (900 mil y 300 mil), así que no miden la utilidad del modelo: el corte se escoge con los costos.

Área bajo la curva ROC, 0,79: en el 79 % de los pares de una salida con avistamiento y otra sin él, el modelo da más probabilidad a la primera.

## P6

Recomiendo zarpar solo cuando la probabilidad pronosticada sea al menos 0,70, el corte de menor costo en el registro (105,0 millones en 900 salidas). En la temporada reciente esa regla zarpa en 335 salidas y reprograma 115: 46 zarpan sin avistar y 49 reprogramadas habrían avistado. Cuesta 56,1 millones, frente a 100,8 de salir siempre y 76,5 del corte 0,5. Ahorra 44,7 millones por temporada frente a salir siempre (IC 95 % por remuestreo: 30,6 a 60,3 millones).

Zarpar conviene cuando el costo esperado de la devolución no supera el de reprogramar: 900(1 − p) ≤ 300p, es decir p ≥ 900/(900 + 300) = 0,75. El 0,70 del registro casi empata con 0,75 (105,3 millones). Como la devolución cuesta el triple, la regla exige una probabilidad alta para zarpar. Si la devolución costara 300 mil, el corte bajaría a 0,5.

*Figura sugerida: «Costo de la regla de salida según el corte» (cuaderno, P6).*

## P7

Por jornada se cuentan más ballenas en el norte (10,67 frente a 6,71), pero por hora el sur cuenta más (1,95 frente a 1,63), porque el norte se atiende casi el doble de horas (6,5 frente a 3,4 por jornada).

Con la misma temporada y el mismo oleaje, el Poisson con exposición estima que en el sur pasan 1,19 veces las ballenas por hora del norte (IC 95 %: 1,08 a 1,31).

Sin exposición, el coeficiente de sur cambia de signo (−0,464; razón 0,63, de 0,57 a 0,69): compara ballenas por jornada y mezcla el lugar con las horas de observación, que en el sur son la mitad. La decisión 3 pregunta por ballenas por hora, así que la responde el modelo con exposición.

| Poisson | coef. sur | EE | razón sur/norte (IC 95 %) |
|---|---|---|---|
| con exposición | 0,174 | 0,049 | 1,19 (1,08 a 1,31) |
| sin exposición | −0,464 | 0,049 | 0,63 (0,57 a 0,69) |

## P8

El supuesto de varianza del Poisson no se cumple: la dispersión de Pearson es 5,93, cuando debería ser cercana a 1, y hay 11 filas con cero ballenas donde el Poisson espera 0,6 (la binomial negativa espera 9,8, con α = 0,51).

La estimación de sur cambia poco, pero el error estándar se multiplica por 2,3 y el valor p pasa de 0,0004 a 0,23. El Poisson subestimaba la incertidumbre.

La gerencia no construye el embarcadero del sur: con la binomial negativa, la razón de tasas sur/norte es 1,15 (IC 95 %: 0,92 a 1,43) y el límite inferior queda bajo 1. El Poisson habría llevado a construirlo (1,08 a 1,31).

Para la gerencia: el censo no muestra que por el sur pasen más ballenas por hora que por el norte; la diferencia puede ir desde 8 % menos hasta 43 % más.

| | coef. sur | EE | p | razón sur/norte (IC 95 %) |
|---|---|---|---|---|
| Poisson | 0,174 | 0,049 | 0,0004 | 1,19 (1,08 a 1,31) |
| Binomial negativa | 0,137 | 0,114 | 0,23 | 1,15 (0,92 a 1,43) |

## P9

Contienen el valor verdadero el intervalo del coeficiente de hidrófono (0,66 a 1,39; verdad 1,00), los del efecto promedio (por ejemplo, 5,6 a 12,9 puntos en temporada plena; verdad 8,98) y el de sur en la binomial negativa (−0,09 a 0,36; verdad 0). El del Poisson (0,08 a 0,27) no.

En 1000 réplicas, el intervalo contiene la verdad el 94,1 % de las veces en la logística (error de Monte Carlo 0,75 puntos), el 95,1 % en la binomial negativa (0,68) y solo el 55,2 % en el Poisson (1,57).

Las dos primeras quedan dentro de dos errores de Monte Carlo del 95 %. El Poisson supone varianza igual a la media, pero un multiplicador no registrado de cada fila la infla (dispersión mediana de 5,5): su intervalo, demasiado estrecho, falla casi la mitad de las veces. La binomial negativa recoge ese exceso con α.

*Figura sugerida: «Cobertura de los intervalos» (cuaderno, P9).*

## Para la gerencia

Alquilar el hidrófono solo en las semanas 1 a 4 y 13 a 16: allí sube la probabilidad de ver ballenas unos 19 puntos porcentuales (entre 13 y 26); en las semanas 5 a 12, solo unos 9 (entre 6 y 13), menos de los 10 que lo hacen rentable. Zarpar solo cuando la probabilidad pronosticada de ver ballenas sea de al menos 70 %: en la última temporada habría ahorrado 44,7 millones de pesos frente a salir siempre (entre 30,6 y 60,3 millones). No construir el embarcadero del sur: se contaron 1,95 ballenas por hora y en el norte 1,63, pero el censo no asegura que el sur sea mejor (podría tener entre 8 % menos y 43 % más).
