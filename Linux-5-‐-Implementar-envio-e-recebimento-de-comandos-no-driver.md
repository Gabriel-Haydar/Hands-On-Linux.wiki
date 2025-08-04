Descreva o funcionamento da função usb_bulk_msg

Grave uma demonstração de tudo funcionado e adicione no fim dessa pagina da wiki

Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)


# Relatório

O driver SmartLamp utiliza a função `usb_bulk_msg` do subsistema USB do kernel Linux para realizar comunicação síncrona entre o notebook e o dispositivo USB, no caso, um ESP32. 

A `usb_bulk_msg` é responsável pela transferência de dados via comunicação serial com o ESP32, possibilitando o envio de comandos e a leitura das respostas.

---

## Operações com usb_bulk_msg

### 1. Envio de comandos

Quando uma ação é executada nos arquivos do dispositivo em `/sys/kernel/smartlamp/`, por exemplo, escrever um valor para o LED, então o driver formata o comando em texto e envia ao ESP32 via bulk transfer:

```c
ret = usb_bulk_msg(
    smartlamp_device,
    usb_sndbulkpipe(smartlamp_device, usb_out),
    usb_out_buffer,
    strlen(usb_out_buffer),
    &actual_size,
    1000
);
```

- `smartlamp_device`: ponteiro para a estrutura do dispositivo USB.
- `usb_sndbulkpipe(smartlamp_device, usb_out)`: prepara o endpoint para envio de dados.
- `usb_out_buffer`: buffer contendo os dados a serem enviados.
- `strlen(usb_out_buffer)`: tamanho dos dados a serem enviados (número de bytes).
- `&actual_size`: ponteiro para variável que recebe a quantidade de bytes efetivamente enviados.
- `1000`: timeout em milissegundos.

---

### 2. Recebimento de respostas

Após o envio do comando, o driver aguarda a resposta do ESP32 para confirmar a execução ou obter informações (ex.: valor do sensor LDR):

```c
ret = usb_bulk_msg(
    smartlamp_device,
    usb_rcvbulkpipe(smartlamp_device, usb_in),
    usb_in_buffer,
    min(usb_max_size, MAX_RECV_LINE),
    &actual_size,
    1000
);
```

- `smartlamp_device`: ponteiro para a estrutura do dispositivo USB.
- `usb_rcvbulkpipe(smartlamp_device, usb_in)`: prepara o endpoint para recebimento de dados.
- `usb_in_buffer`: buffer onde os dados recebidos serão armazenados.
- `min(usb_max_size, MAX_RECV_LINE)`: tamanho máximo do buffer de recepção.
- `&actual_size`: ponteiro para variável que recebe o número de bytes efetivamente lidos.
- `1000`: timeout em milissegundos.
```

1. Thiago Vítor Gomes Pereira: Escrita do código e relátorio
2. Suelen Pereira: Sugestões do código 
<video width="320" height="240" controls>
  <source src="https://drive.google.com/file/d/1BUiiGKDhpMQkNY2AXgcD7PlQTC0fNj6O/view?usp=drive_link" type="video/mp4">
  Seu navegador não suporta o elemento de vídeo.
</video>