# Ruta

App para medir la conducción en carretera desde el móvil: velocidad máxima, frenadas bruscas, acelerones, curvas fuertes y la velocidad de cada tramo del recorrido.

**Abrirla:** https://davizz-dev13.github.io/ruta/ (mejor en Chrome, en el móvil; se puede añadir a la pantalla de inicio).

## Cómo se usa

1. Abre el enlace en el móvil y permite la ubicación (solo la primera vez).
2. Móvil en el soporte, cargado y con la pantalla encendida.
3. *Empezar* al salir, *Terminar* al llegar.
4. Al terminar sale el resumen: velocidad máxima, frenadas, tramos y mapa. El trayecto se queda guardado en el teléfono.

## Qué mide

- Velocidad máxima sostenida (media de 3 s) y pico instantáneo, distancia, tiempo y media en movimiento.
- Frenadas bruscas: velocidad de entrada y salida, fuerza en m/s² y duración. Umbral configurable (2,2 / 3,0 / 4,0 m/s²).
- Acelerones (≥ 2,5 m/s²) y curvas fuertes (≥ 3,5 m/s² laterales).
- Tramos entre paradas (semáforos, cruces) con media, máxima, duración y eventos, y barras cada 400 m.
- Exportación a GPX, CSV y JSON.

Todo corre en el navegador: los datos no salen del teléfono. El fondo del mapa usa OpenStreetMap y necesita conexión; sin ella la ruta se dibuja igual.

## Código

Un único `index.html`, sin dependencias ni compilación.
