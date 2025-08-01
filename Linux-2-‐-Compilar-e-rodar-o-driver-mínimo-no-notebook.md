## 2.a. Meu primeiro passo foi descarregar o driver padrão do ESP32.

Para garantir que nosso driver probe.c seja o único a ser carregado, é necessário descarregar o driver padrão do kernel (cp210x) que lida com o ESP32 utilizado. Para fazer isso, utilizei o seguinte comando no terminal:

`sudo rmmod cp210x`

Este comando remove o módulo cp210x da memória do kernel, liberando o dispositivo para ser gerenciado pelo nosso novo driver.

## 2.b. Meu segundo passo foi encontrar os IDs da Smartlamp

Para que o nosso driver probe.c seja capaz de reconhecer a Smartlamp, ele precisa saber o ID do Fornecedor (Vendor ID) e o ID do Produto (Product ID). Esses valores são únicos para cada dispositivo USB. Para encontrá-los, utilizei o comando lsusb.


Inicialmente conectei a Smartlamp à porta USB. Em seguida, executei o seguinte comando para listar todos os dispositivos USB conectados:

`lsusb`

No entanto, para uma busca mais precisa, utilizei o comando lsusb -v smartlamp. O comando final que me deu as informações detalhadas foi:

`lsusb -v`

A saída desse comando me forneceu os IDs necessários para configurar o driver.

## 2.c. Meu terceiro passo foi compilar e inserir o módulo no kernel

Após ajustar o Makefile para compilar o arquivo probe.c, executei o comando make para gerar o módulo do kernel (.ko). O comando é o seguinte:


`make`

Com o módulo .ko gerado, utilizei o comando insmod para inseri-lo no kernel.


`sudo insmod probe.ko`

Com o módulo carregado, a Smartlamp foi conectada na porta USB do notebook. Para verificar se o driver foi carregado com sucesso, executei o comando dmesg. A saída apresentou a mensagem "SmartLamp: Dispositivo conectado ...", confirmando que o driver reconheceu o dispositivo.


## Integrantes e Contribuições

### Gabriel Isaac Gonçalves Haydar
Contribuição: Responsável pela busca pelos IDs, atualização do probe.c, compilação, testes e escrita deste relatório.

### Suelen da Silva Pereira
Contribuição: Responsável por auxiliar com as mesmas atividades acima, dando ideias, pesquisando comandos e analisando saídas no terminal.
