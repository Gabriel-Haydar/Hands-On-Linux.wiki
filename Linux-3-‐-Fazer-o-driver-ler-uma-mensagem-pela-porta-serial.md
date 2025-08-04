O objetivo principal desta task foi evoluir o driver para que ele pudesse ativamente ler a porta serial, receber uma mensagem enviada pelo ESP32, processar essa mensagem e extrair um valor numérico específico, armazenando-o em uma variável dentro do próprio driver.<br>

Implementação da Leitura e Processamento<br>
A lógica foi implementada na função usb_read_serial(), que realiza duas operações críticas: a montagem da mensagem recebida e a extração do valor do sensor.
1. Montagem e Armazenamento da Mensagem

A comunicação via USB não garante que os dados cheguem em um único pacote. Uma mensagem como "RES GET_LDR 55\n" pode chegar fragmentada. Para lidar com isso, foi implementada a seguinte estratégia:

Leitura em Loop: A função usb_bulk_msg é chamada repetidamente dentro de um laço while. A cada iteração, ela lê qualquer "pedaço" de dado que tenha chegado da porta USB e o armazena temporariamente no buffer usb_in_buffer.<br>

Construção da Mensagem Completa: O conteúdo de usb_in_buffer é copiado para o final de um buffer maior e persistente, chamado response_buffer. Esse processo acumula os fragmentos na ordem em que chegam.<br>

Detecção de Fim de Mensagem: O laço de leitura continua até que um caractere de quebra de linha (\n) seja encontrado dentro do response_buffer. Este caractere, enviado pelo Serial.println() do ESP32, sinaliza que a mensagem completa foi recebida e montada com sucesso.

2. Extração do Valor Inteiro

Uma vez que a mensagem completa está armazenada em response_buffer, o próximo passo é extrair o valor numérico do LDR.

Validação da Mensagem: Primeiramente, a função strstr é utilizada para verificar se a resposta contém o prefixo esperado "RES GET_LDR". Isso garante que o driver está processando a mensagem correta, ignorando qualquer dado inválido.

Extração com sscanf: A função sscanf é a ferramenta principal para a extração. Ela funciona como um "leitor de formatos", aplicando o padrão "RES GET_LDR %d" à string recebida. O especificador %d instrui a função a encontrar e extrair um número inteiro (decimal) da posição correspondente na string.

Armazenamento do Valor: Se a operação for bem-sucedida, o número extraído é armazenado em uma variável local. A função usb_read_serial então retorna este valor.

Com essa implementação, o driver se tornou capaz de se comunicar efetivamente com o hardware. Ele lê e monta a resposta enviada pelo ESP32 e extrai com precisão a informação relevante (o valor do LDR), armazenando-a na variável LDR_value e cumprindo o objetivo da task.

Alunos responsáveis pela task: Gabriel Haydar, Matheus Andrade, Suelen Pereira e Thiago Vítor.

A implementação do código do arquivo serial.c foi feita principalmente por Gabriel e Suelen, com alterações e revisão feitas por Matheus, Suelen e Thiago.

As principais dificuldades encontradas nesta task foram a interpretação do que a task estava pedindo e como realizar a sua implementação. Tais dificuldades foram superadas com a ajuda do monitor Mateus (que esclareceu algumas dúvidas, principalmente sobre como tratar a mensagem vinda do ESP32) e com o debate de ideias e pesquisas feitas por todos os responsáveis pela task.
