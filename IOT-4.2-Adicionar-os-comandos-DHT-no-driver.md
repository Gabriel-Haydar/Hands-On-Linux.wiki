Descreva a sua implementação.

Foram criados arquivos temp e hum no sysfs usando a struct kobject, e nos if/else da função attr_show foram adicionados os comandos GET_TEMP e GET_HUM para ler os valores da temperatura e da umidade, enquanto no attr_store bloqueia a escrita nesses arquivos, já que esses dados vêm direto dos sensores.


Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)
1. Suelen
2. Thiago