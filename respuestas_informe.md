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

La prueba contrasta si la razón de momios del hidrófono es igual en la temporada plena y en el resto. No se rechaza: G = 0,11, 1 grado de libertad, p = 0,74. El modelo con el producto da 3,04 (IC 95 %: 1,59 a 5,79) en temporada plena y 2,66 (1,71 a 4,13) en el resto; los intervalos se solapan y son anchos, así que no se muestra diferencia, sin probar que no exista.

No contradice la P3. Con la misma razón de momios, el aumento en puntos depende de la probabilidad sin hidrófono: cerca del 100 % queda poco margen. Por eso el modelo sin producto ya da 9,2 puntos en temporada plena y 19,4 en el resto, y el modelo con producto da casi lo mismo (10,0 y 18,7).

Decido con el modelo de P2: la prueba no justifica el parámetro adicional, el AIC sube de 791,4 a 793,3 y el modelo más simple pronostica con menos varianza.
