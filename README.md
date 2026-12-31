# LAB03: comunicação serial (PISO e SIPO)

Manda um byte de um registrador para outro, um bit de cada vez.
Feito em esquemático no Quartus.

- `SW7..SW0`: o byte
- `PB0`: carrega o byte no PISO e zera o SIPO
- `PB1`: clock manual, cada aperto passa um bit
- `SW8`: escolhe qual dos dois aparece nos LEDs
- HEX1-HEX0 mostram o PISO (envia) e HEX5-HEX4 o SIPO (recebe)

Depois de 8 apertos, o byte passou inteiro para o outro lado.

Abrir `LAB03.qpf`.
