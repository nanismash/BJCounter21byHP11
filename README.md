# BJ Counter
**Contador de cartas profesional para Blackjack — iOS & Android (PWA)**

---

## Cómo usar la app

1. **Selecciona el sistema** desde el menú ☰ (arriba a la derecha): Hi-Lo o KO.
2. **Elegí la cantidad de mazos** que usa la mesa (1 a 8). Por defecto está en 8.
3. **Tapeá las cartas** a medida que las ves caer en la mesa. Cada carta actualiza automáticamente el Running Count, el gráfico y el log de actividad.
4. **Usá "Tap rápido"** (+1 / 0 / −1) si preferés contar sin identificar la carta exacta.
5. **Para pedir recomendación de jugada**: seleccioná tus dos cartas y la carta visible del dealer en los selectores, después tapeá ⚡ Obtener Recomendación. La app aplica Basic Strategy + las desviaciones del sistema activo y te da la jugada óptima con explicación.
6. **El campo "Cartas restantes"** se descuenta automáticamente. Si necesitás ajustarlo manualmente, escribí el valor y la app infiere el número de mazos correspondiente.
7. **El Running Count** también es editable manualmente (por ejemplo si perdiste un valor en medio de una mano).
8. **Reiniciar conteo** vuelve todo al estado inicial del shoe.

---

## Reglas del Blackjack que asume la app

La estrategia y las desviaciones están calibradas para el formato más común en casinos:

- **Manos de 6 a 8 mazos** (shoe).
- **Dealer planta en Soft 17** (S17). Es decir, el dealer debe pedir carta cuando tiene As + 6.
- **Double After Split (DAS)** permitido.
- **Surrender** disponible (la app lo indica cuando es la jugada óptima; si tu mesa no lo permite, hay una Opción B).
- **Re-split** no se considera en las recomendaciones.
- **Blackjack paga 3:2** (la app lo indica; si tu mesa paga 6:5, el edge de la casa sube y el conteo pierde parte de su valor).

---

## Sistema Hi-Lo

El sistema más clásico y más enseñado. Es **balanceado**: los valores suman cero con un mazo completo.

### Valores de las cartas

| Carta | Valor |
|-------|-------|
| 2, 3, 4, 5, 6 | +1 |
| 7, 8, 9 | 0 |
| 10, J, Q, K, A | −1 |

### True Count (TC)

El Running Count solo dice cuántas cartas favorables/desfavorables han salido. El **True Count** normaliza ese dato según cuántos mazos quedan sin jugar:

**TC = Running Count ÷ Mazos restantes**

Con pocas cartas en el shoe, cada carta tiene más impacto → el TC sube o baja más rápido. Es la métrica que manda las desviaciones y el betting en Hi-Lo.

### Desviaciones en Hi-Lo

La app implementa tres familias de desviaciones sobre Basic Strategy:

**Illustrious 18** — las 18 desviaciones más valiosas en EV. Mainly stand/hit con manos de 12-16 contra diferentes cartas del dealer, y doubles con 9/10/11. Cada una tiene un TC mínimo que activa la desviación.

**Fab 4 Surrender** — 4 desviaciones de surrender que son las más rentables cuando la mesa las permite: 15 contra 10, 15 contra A, 16 contra 9, 16 contra 10. Se activan en TC bajo o neutro.

**Split deviations** — dividir 10s contra 4/5/6 en TC alto, no dividir 9s contra 7 en TC alto, no dividir 8s contra 10/A en TC bajo.

### Unidades de apuesta (Hi-Lo)

Basado en Kelly Criterion sobre el TC. El spread va de 1 unidad (TC ≤ 1) hasta 12 unidades (TC extremadamente alto), con pasos finos cada medio punto de TC. La pulsación del betting sube gradualmente para no llamar la atención.

---

## Sistema KO (Knockout)

Diseñado por Fred Halliday y Ken Snyder. Es **desbalanceado**: con un mazo completo los valores NO suman cero, sino −4 por mazo. Esto significa que no necesitás dividir por mazos restantes para tomar decisiones — el Running Count solo ya tiene toda la información que necesitás.

### Valores de las cartas

| Carta | Valor |
|-------|-------|
| 2, 3, 4, 5, 6, **7** | +1 |
| 8, 9 | 0 |
| 10, J, Q, K, A | −1 |

La diferencia clave vs Hi-Lo: **el 7 vale +1** (no 0). Es lo que genera el desbalance.

### Running Count inicial

En KO el RC no empieza en 0. Empieza en **−4 × cantidad de mazos**. Con 8 mazos: RC inicial = −32. Esto es parte del diseño: el punto de referencia (Key Count) desde donde las decisiones cambian está en un valor absoluto que depende de los mazos.

### Key Count y Pivot

El **Key Count** es el RC desde donde empieza a ser favorable apostar más. En la implementación de la app es `inicio + 4` (ej: con 8 mazos, Key Count = −28). Por encima del Key Count las apuestas suben; por debajo, se mantiene el mínimo.

### Desviaciones en KO

En KO todas las desviaciones se evalúan contra el RC directamente (sin dividir por mazos). La app implementa 21 desviaciones:

- **Stand** con 12-16 contra diferentes cartas del dealer según el RC.
- **Double** con 9 contra 2, 3 y 7; con 10 contra 10 y A; con 11 contra A.
- **Split** de 10s contra 4, 5 y 6 en RC extremadamente favorable; no dividir 9s contra 7 en RC favorable.

No hay surrenders ni hit-deviations en KO: es parte de la filosofía de simplificidad del sistema. El jugador KO toma menos decisiones de excepción, lo que reduce errores bajo presión.

### Unidades de apuesta (KO)

En KO el betting no usa TC ni Kelly clásico. Usa el RC relativo al inicio con un spread 1:12 y pasos cada 4 puntos de RC. Es más grueso que Hi-Lo (8 niveles vs 14) pero más fácil de recordar en la mesa. La apuesta empieza a subir cuando el RC pasa el Key Count.

---

## Diferencias resumidas: Hi-Lo vs KO

| Aspecto | Hi-Lo | KO |
|---------|-------|----|
| Balance | Balanceado (suma 0) | Desbalanceado (suma −4/mazo) |
| Carta 7 | 0 | +1 |
| RC inicial | 0 | −4 × mazos |
| Métrica para decisiones | True Count (RC ÷ mazos restantes) | Running Count directamente |
| Surrender deviations | Sí (Fab 4) | No |
| Niveles de betting | 14 (pasos finos) | 8 (pasos cada 4 puntos) |
| Complejidad | Media | Baja |
| Precisión | Alta | Media-alta |

---

## Gráfico y Log

El **gráfico** muestra la evolución del Running Count en tiempo real durante la sesión. Tiene escala Y dinámica, línea de cero marcada cuando está en rango, y un punto verde que indica el valor actual.

El **log de actividad** registra cada carta, cada tap rápido, cada recomendación y cada edición manual. Se limpia al reiniciar o cambiar de sistema.

---

## Características adicionales

- **Frases célebres rotativas**: La app muestra frases sobre blackjack, conteo de cartas y casino que rotan cada 15 segundos para mantener el ambiente del juego.
- **Badge de ventaja**: Muestra tu ventaja estimada sobre la casa en porcentaje basado en el TC actual (Hi-Lo) o el RC equivalente (KO).
- **Orientación portrait fija**: La app bloquea rotación a landscape para mejor experiencia de uso con una mano.
- **Offline-ready**: Una vez cargada, funciona completamente sin conexión gracias al service worker.

---

## Instalación como PWA

En **iOS Safari**: abrí la app en el browser, tapeá el icono de compartir (↑) y seleccioná "Añadir a la pantalla de inicio".

En **Android Chrome**: abre la app, aparecerá un banner "Añadir a pantalla de inicio" automáticamente, o usá el menú ⋮ → "Instalar app".

Una vez instalada funciona sin conexión (service worker cachea todos los recursos).

---

*Para uso educativo y académico únicamente.*
