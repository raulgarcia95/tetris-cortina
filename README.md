# Tetris en la cortina

Juego de Tetris para una cortina LED de 20 × 20 (400 LEDs) que se controla con la app Surplife.
La página se conecta a la cortina por Bluetooth desde Chrome para Android y usa el mismo
comando de dibujo en directo que la app, así que no hace falta cambiar nada en la cortina.

**Jugar:** https://raulgarcia95.github.io/tetris-cortina/

1. Cierra Surplife del todo (la cortina solo acepta una conexión).
2. Abre el enlace en Chrome para Android y pulsa «Conectar cortina».
3. Elige la cortina (`IOTBT…`), prueba con «Esquinas» y pulsa «Empezar».

Controles: botones en pantalla o un mando Bluetooth emparejado al móvil.

## Protocolo (medido con un registro HCI)

- Servicio `0xFFFF`, escritura en la característica `0xFF01` (sin respuesta), avisos en `0xFF02`.
- Envoltorio: `01 <seq> 80 00 <len16> <len16+1> 0A <comando>`.
- Pintar en directo: `E2 06 <tono/2> <saturación 0-100> <brillo 0-100> <50 bytes de máscara>`;
  cada bit de la máscara es un LED (bit más alto primero). Índice del LED = columna × 20 + fila,
  empezando arriba a la izquierda.
