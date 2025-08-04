Descrever o esquema de montagem indicando os pinos usados e fotos da montagem e interação com o monitor serial
Descreva a normalização e a escala usada nos dois comandos
Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

### Relatório 

Neste projeto de IoT, reaproveitamos o esquema físico utilizado anteriormente no Hand-On-Linux, mantendo os componentes LED e LDR, e adicionando um novo sensor: o **DHT11**, responsável pela medição de **temperatura** e **umidade**. Para o funcionamento correto do DHT11, foi utilizado um resistor de **10kΩ** como **pull-up** entre o pino de dados e o VCC, conforme orientação do datasheet do sensor.

Os valores de **temperatura (°C)** e **umidade relativa do ar (%)** são lidos diretamente pelo ESP32 e enviados ao Monitor Serial através dos comandos `GET_TEMP` e `GET_HUM`. **Esses dados não passam por normalização nem reescalonamento**, são transmitidos conforme o valor bruto fornecido pelo sensor.

Diferente do valor do LDR, que é normalizado para a faixa de 0 a 100, os valores do DHT11 permanecem em sua **escala real**, garantindo maior precisão e clareza na leitura dos dados ambientais.

<img width="184" height="149" alt="monitor_serial" src="https://github.com/user-attachments/assets/4c01bd1e-3277-4b76-8ceb-8b262d1608ba" />


1. Thiago Vítor Gomes Pereira: Montagem do código 
2. George D'Paula Galucio da Silva: Montagem do esquema


