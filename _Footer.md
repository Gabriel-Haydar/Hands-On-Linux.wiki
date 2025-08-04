Componentes utilizados:
Placa de desenvolvimento ESP32
1 LED da cor verde
1 sensor LDR
1 resistor de 220 ohm (para o LED)
1 resistor de 10k ohm (para o LDR)
Protoboard
Fios Jumper

Esquema de montagem:

1 - Circuito do LED
A perna mais longa do LED (Anodo, lado positivo) é conectada a uma das extremidades do resistor de 220 ohm.
A outra extremidade do resistor de 220 ohm é conectada ao pino GPIO 22 da placa ESP32.
A perna mais curta do LED (Catodo, lado negativo) é conectada diretamente a um pino GND (Terra) da placa ESP32.

2 - Circuito do LDR
Para que o ESP32 possa ler a variação de intensidade de luz, o circuito do sensor LDR é montado junto com um circuito divisor de tensão e um resistor fixo.
Uma perna do LDR é conectada ao pino de alimentação 3.3V da placa ESP32.
A outra perna do LDR é conectada a duas coisas simultaneamente:
Ao pino de entrada analógica GPIO 34 da placa ESP32.
A uma das extremidades do resistor de 10k ohm.
A outra extremidade do resistor de 10k ohm é conectada a um pino GND (Terra) da placa ESP32.

Alunos responsáveis pela task: George D’Paula, Matheus Andrade e Thiago Vitor.

Todos os responsáveis pela task desenvolveram a implementação do circuito.
A lógica do código utilizado na task foi desenvolvida principalmente por George, com alterações, revisão e melhorias feitas por Matheus e Thiago.
Todos os responsáveis pela task contribuíram com debate de ideais e pesquisa para desenvolver o que estava sendo solicitado na especificação da task.
