<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## Cómo funciona

Semáforo digital con temporizador, controlado por pulsos de reloj. Un display de 7 segmentos muestra la cuenta regresiva de cada fase:

1. **Verde:** cuenta de 4 a 1 en 8 pulsos (cada dígito dura 2 pulsos).
2. **Fase "A" (amarillo):** transición de 1 pulso hacia el rojo.
3. **Rojo:** cuenta de 3 a 1.

Si la solicitud peatonal (DIP) está en 1 cuando el display llega a 2 o 1, el verde se corta y pasa directo a la fase "A". Después, el rojo se extiende con una cuenta de 5 a 1 y el punto decimal del display se enciende para indicar que los peatones pueden cruzar.

## Cómo probarlo

1. Aplica pulsos de reloj para avanzar el temporizador.
2. Con el DIP peatonal en 0, observa el ciclo normal: verde (4→1), "A" y rojo (3→1).
3. Pon el DIP peatonal en 1 durante el verde: el verde se interrumpe, aparece "A" y el rojo cuenta de 5 a 1 con el punto decimal encendido.
4. Regresa el DIP a 0 para volver al ciclo normal.

## Hardware externo

- Display de 7 segmentos (con punto decimal)
- DIP switch o botón para la solicitud peatonal
- LEDs verde, amarillo y rojo (opcional)
