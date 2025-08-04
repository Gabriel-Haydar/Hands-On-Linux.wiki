Componentes utilizados:<br>
Placa de desenvolvimento ESP32<br>
1 LED da cor verde<br>
1 sensor LDR<br>
1 resistor de 220 ohm (para o LED)<br>
1 resistor de 10k ohm (para o LDR)<br>
Protoboard<br>
Fios Jumper<br>

Esquema de montagem:

1 - Circuito do LED<br>
A perna mais longa do LED (Anodo, lado positivo) é conectada a uma das extremidades do resistor de 220 ohm.<br>
A outra extremidade do resistor de 220 ohm é conectada ao pino GPIO 22 da placa ESP32.<br>
A perna mais curta do LED (Catodo, lado negativo) é conectada diretamente a um pino GND (Terra) da placa ESP32.<br>

2 - Circuito do LDR<br>
Para que o ESP32 possa ler a variação de intensidade de luz, o circuito do sensor LDR é montado junto com um circuito divisor de tensão e um resistor fixo.<br>
Uma perna do LDR é conectada ao pino de alimentação 3.3V da placa ESP32.<br>
A outra perna do LDR é conectada a duas coisas simultaneamente:<br>
Ao pino de entrada analógica GPIO 34 da placa ESP32.<br>
A uma das extremidades do resistor de 10k ohm.<br>
A outra extremidade do resistor de 10k ohm é conectada a um pino GND (Terra) da placa ESP32.<br>

Alunos responsáveis pela task: George D’Paula, Matheus Andrade e Thiago Vitor.<br>

Todos os responsáveis pela task desenvolveram a implementação do circuito.<br>
A lógica do código utilizado na task foi desenvolvida principalmente por George, com alterações, revisão e melhorias feitas por Matheus e Thiago.<br>
Todos os responsáveis pela task contribuíram com debate de ideais e pesquisa para desenvolver o que estava sendo solicitado na especificação da task.
![WhatsApp Image 2025-08-04 at 15 37 21](https://github.com/user-attachments/assets/98d5f168-a7d1-4e62-b0a1-05da68d9bac1)
![WhatsApp Image 2025-07-29 at 18 36 43](https://github.com/user-attachments/assets/db756790-9500-419a-9fec-dc9b56fff25d)
![prototipo-image1](https://github.com/user-attachments/assets/467bad9f-24cf-4197-9fcb-fa590e74f0ff)
