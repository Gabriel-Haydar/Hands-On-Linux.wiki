**# Descreva brevemente o que é o sysfs:**

O sysfs permite que o usuário se comunique com dispositivos como o SmartLamp por meio de arquivos.
Com o driver, o sistema cria dois arquivos (led e ldr) que podem ser acessados pelo terminal.
Usando cat, é lido os valores atuais (ex: da luz ambiente).
Usando echo, o usuário pode enviar comandos (ex: ligar o LED).
O driver também mostra mensagens quando o dispositivo é conectado ou removido da USB.

**# Descreva os atributos da struct kobj_attribute :**

kobj_attribute define os arquivos led e ldr no sysfs.
A macro __ATTR diz o nome do arquivo, quem pode acessar e quais funções o driver vai usar para ler e escrever.

**# Liste os seus 4 atributos e explique as suas funções:**


static struct kobj_attribute  led_attribute = __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);
static struct kobj_attribute  ldr_attribute = __ATTR(ldr, S_IRUGO | S_IWUSR, attr_show, attr_store)


Dado o código acima, é criada uma estrutura kobj_attribute que contem:
 
O atributo para nome do arquivo que esta sendo descrita na primeira parte do código como ( led, ldr ). 

Permissão de leitura e escrita (S_IRUGO | S_IWUSR): 
(S_IRUGO) ou seja permite a leitura tanto par ao usuário proprietário, grupo ou outros que tem acesso ao sistema e  (S_IWUSR) que permite a escrita para o usuário proprietário ou o usuário root,

Função de leitura (attr_show) e escrita ( attr_store):
Por meio do cat o arquivo sysfs é exibido para o usuário ler e  por meio do echo o usuário pode escrever no arquivo sysfs.

**# Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)**
1. Suelen
2. Thiago 

