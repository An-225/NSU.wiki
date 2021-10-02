# TG2 - Levantamento de Requisitos

## Listas de requisitos

### Alessandro

* O software deve conseguir acessar o calendário pessoal do aluno em sua conta do moodle;

* O software deve possuir foco em produtividade, assim minimizando etapas para a importação e também para a inclusão. 

* O software deve importar as atividades do moodle para si e listá-las em forma de lembretes em um calendário. 

* O software deve aceitar alterações nas suas tarefas e inclusão de novas tarefas

* O software deve aceitar a importação de múltiplas entradas.

### Nathan

* Deve ser capaz de colher a lista de tarefas do Moodle

* Deve ser capaz de atualizar esta lista automaticamente

* Deve ser capaz de emitir alertas sobre entregas próximas ao  fim do prazo

* Deve ser capaz de rodar em segundo plano

* Deve ser capaz de iniciar junto ao sistema

* Deve ser de fácil configuração

* Deve possuir um interface simples

### Pedro

* O usuário pode visualizar o histórico de últimos eventos gerenciados

* O usuário pode filtrar a visualização dos eventos registrados 

* O usuário pode filtrar os eventos a registrar

* O programa deve funcionar com uma página já autêntica, sem * armazenamento de info

* O retorno deve ser simples e rápido

* Deve haver uma ordenação dos requisitos por prazo restante

* O usuário pode visualizar a data do ato de gerenciamento p/ item

* O usuário pode visualizar o endereço original do item gerenciado

* O usuário pode retirar um registo à mercê de sua vontade

## Lista unificada

### Funcionais

* O software deve conseguir acessar o calendário pessoal do aluno em sua conta do moodle;

* O software deve possuir foco em produtividade, assim minimizando as etapas para a importação e também para a inclusão.

* O software deve importar as atividades do moodle para si e  listá-las em forma de lembretes em um calendário.

* O software deve aceitar alterações nas suas tarefas e inclusão de novas tarefas.

* Deve ser capaz de atualizar esta lista automaticamente

* Deve ser capaz de emitir alertas sobre entregas próximas ao fim do prazo

* O usuário pode visualizar o histórico de últimos eventos gerenciados

* O usuário pode filtrar a visualização dos eventos registrados

* Deve haver uma ordenação dos requisitos por prazo restante

* O usuário pode retirar um registo à mercê de sua vontade

### Não funcionais

* Deve ser capaz de rodar em segundo plano

* Deve ser capaz de iniciar junto ao sistema

* Deve ser de fácil configuração

* Deve possuir um interface simples

* O usuário pode filtrar os eventos a registrar

## Casos de uso

### Diagrama

### Especificações (mínimas)

| Identificação      | U - 000 |
| ------------------ | ------- |
| Nome               | exemplo |
| Atores             | exemplo |
| Sumário            | exemplo |
| Pré-condições      | exemplo |
| Pós-condições      | exemplo |
| Pontos de Inclusão | exemplo |
| Pontos de Extenção | exemplo |

| Identificação      | U - 0001                                 |
| ------------------ | ---------------------------------------- |
| Nome               | Alterar tarefa                           |
| Atores             | Aluno                                    |
| Sumário            | Alterar uma tarefa  já cadastra          |
| Pré-condições      | Existir pelo menos uma tarefa cadastrada |
| Pós-condições      | Alterar uma tarefa do sistema            |
| Pontos de Inclusão | Nenhum                                   |
| Pontos de Extensão | Nenhum                                   |

| Identificação      | U - 0010                                                             |
| ------------------ | -------------------------------------------------------------------- |
| Nome               | Visualizar tarefa                                                    |
| Atores             | Aluno                                                                |
| Sumário            | Visualizar mais informação sobre uma tarefa                          |
| Pré-condições      | Existir pelo menos uma tarefa cadastrada                             |
| Pós-condições      | Exibir os dados extra sobre a tabela como quando a tarefa foi criada |
| Pontos de Inclusão | Nenhum                                                               |
| Pontos de Extensão | Nenhum                                                               |


| Identificação      | U - 0011                                                         |
| ------------------ | ---------------------------------------------------------------- |
| Nome               | Filtrar tarefas                                                  |
| Atores             | Nenhum                                                           |
| Sumário            | Filtrar as tarefas cadastradas no sistema                        |
| Pré-condições      | visualizar calendário                                            |
| Pós-condições      | Exibir o calendário filtrado de acordo com as escolha do usuário |
| Pontos de Inclusão | Nenhum                                                           |
| Pontos de Extensão | Nenhum                                                           |


| Identificação      | U - 0100                         |
| ------------------ | -------------------------------- |
| Nome               | Emitir alerta                    |
| Atores             | Nenhum                           |
| Sumário            | Emite uma notificação de sistema |
| Pré-condições      | Verificar deadline               |
| Pós-condições      | Emitir um alerta                 |
| Pontos de Inclusão | Nenhum                           |
| Pontos de Extensão | Nenhum                           |

| Identificação      | U - 0101                                         |
| ------------------ | ------------------------------------------------ |
| Nome               | Adicionar Tarefa                                 |
| Atores             | Aluno                                            |
| Sumário            | Adiciona uma tarefa pro sistema de gerênciamento |
| Pré-condições      | Software aberto com espaço livre para tarefa     |
| Pós-condições      | Tarefa adicionada e passível de gerenciamento    |
| Pontos de Inclusão | Nenhum                                           |
| Pontos de Extenção | Nenhum                                           |

| Identificação      | U - 0110                                                              |
| ------------------ | --------------------------------------------------------------------- |
| Nome               | Visualizar Calendário                                                 |
| Atores             | Aluno                                                                 |
| Sumário            | Exibe o calendário gerênciado com as tarefas registradas e importadas |
| Pré-condições      | Software aberto e em execução                                         |
| Pós-condições      | Calendário e tarefas atinentes visíveis na interface                  |
| Pontos de Inclusão | Atualizar tarefas                                                     |
| Pontos de Extenção | Filtrar tarefas                                                       |

| Identificação      | U - 0111                                                                                                                          |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Nome               | Importar calendário do moodle                                                                                                     |
| Atores             | Aluno                                                                                                                             |
| Sumário            | Importa, pelo arquivo .ics disponibilizado no link do moodle, informações requisitadas, do calendário e das tarefas já existentes |
| Pré-condições      | Software aberto, com um link funcional e atualizado, disponibilizado no acesso do calendário em uma conta credênciada do moodle   |
| Pós-condições      | Calendário gerênciado incrementado das informações e tarefas requisitadas                                                         |
| Pontos de Inclusão | Nenhum                                                                                                                            |
| Pontos de Extenção | Filtrar importação                                                                                                                |

| Identificação      | U - 1000                                                               |
| ------------------ | ---------------------------------------------------------------------- |
| Nome               | Filtrar Importação                                                     |
| Atores             | Aluno                                                                  |
| Sumário            | Filtra a passagem de informações na importação do calendário do moodle |
| Pré-condições      | Processo de importação iniciado                                        |
| Pós-condições      | Opções de filtro recebidas e aplicadas como mascara na importação      |
| Pontos de Inclusão | Nenhum                                                                 |
| Pontos de Extenção | Nenhum                                                                 |


| Identificação      | U - 1001                                             |
| ------------------ | ---------------------------------------------------- |
| Nome               | Excluir tarefa                                       |
| Atores             | Aluno                                                |
| Sumário            | Exclui uma tarefa existente do calendário            |
| Pré-condições      | Haver pelo menos uma tarefa registrada no calendário |
| Pós-condições      | Tarefa selecionada excluída do calendário            |
| Pontos de Inclusão | Nenhum                                               |
| Pontos de Extenção | Nenhum                                               |

| Identificação      | U - 1010                                    |
| ------------------ | ------------------------------------------- |
| Nome               | Visualizar histórico                        |
| Atores             | Aluno                                       |
| Sumário            | Exibe uma relação de tarefas já finalizadas |
| Pré-condições      | Haver tarefas finalizadas                   |
| Pós-condições      | Lista de tarefas realizadas exibida         |
| Pontos de Inclusão | Nenhum                                      |
| Pontos de Extenção | Nenhum                                      |

| Identificação      | U - 1011                                           |
| ------------------ | -------------------------------------------------- |
| Nome               | Atualizar tarefas                                  |
| Atores             | Nenhum                                             |
| Sumário            | Atualiza a lista de tarefas importadas do moodle   |
| Pré-condições      | Haver pelo menos um calendário do moodle importado |
| Pós-condições      | Lista de tarefas atualizadas                       |
| Pontos de Inclusão | Nenhum                                             |
| Pontos de Extenção | Nenhum                                             |

| Identificação      | U - 1100                                                             |
| ------------------ | -------------------------------------------------------------------- |
| Nome               | Verificar deadlines                                                  |
| Atores             | System task scheduler                                                |
| Sumário            | Procura tarefas com prazo limite próximos e exibe alertas a respeito |
| Pré-condições      | Haver pelo menos uma tarefa no calendário                            |
| Pós-condições      | Alertas exibidos                                                     |
| Pontos de Inclusão | Atualizar tarefas                                                    |
| Pontos de Extenção | Emitir alerta                                                        |


## Lista consolidada

### Tabela de requisitos

| Número do requisito | Descrição                                                                                          | Classificação | Dependências | Esforço | Relevância | Risco |
| ------------------- | -------------------------------------------------------------------------------------------------- | ------------- | ------------ | ------- | ---------- | ----- |
| 00001               | O software deve ser capaz de registrar tarefas independentes de um calendário do Moodle            | RF            | 00000        | Baixo   | Alta       | Médio |
| 00000               | O software deve ser capaz de gerenciar as tarefas (Criar, editar, excluir e completar)             | RF            |              | Médio   | Alta       | Alto  |
| 00010               | O software deve ser capaz de exibir o calendário e as tarefas atinentes                            | RF            | 00000        | Médio   | Alta       | Alto  |
| 00100               | O software deve ser capaz de exibir uma tarefa e seus detalhes                                     | RF            | 00000        | Médio   | Alta       | Alto  |
| 00101               | O software deve ser capaz de importar as atividades do Moodle para si e listá-las em um calendário | RF            | 00000        | Médio   | Alta       | Alto  |
| 00111               | O software deve ser capaz de emitir alertas sobre entregas próximas ao fim do prazo                | RF            | 00000        | Baixo   | Alta       | Médio |
| 01001               | O software deve ser capaz de atualizar tarefas importadas  do Moodle automaticamente               | RNF           | 00101        | Baixo   | Alta       | Alto  |
| 01111               | O software deve ser capaz de rodar em segundo plano                                                | RNF           |              | Médio   | Alta       | Alto  |
| 01011               | O software deve ser capaz de iniciar junto ao sistema                                              | RNF           |              | Baixo   | Alta       | Médio |
| 01010               | O software deve possuir foco em produtividade, assim minimizando etapas                            | RNF           |              | Alto    | Alta       | Médio |
| 01100               | O software deve ser de fácil configuração                                                          | RNF           |              | Alto    | Alta       | Médio |
| 01101               | O software deve possuir um interface simples                                                       | RNF           |              | Alto    | Alta       | Médio |
| 00011               | O software deve ser capaz de filtrar a visualização das tarefas registradas                        | RF            | 00010        | Médio   | Média      | Baixo |
| 01110               | O software deve haver uma ordenação dos requisitos por prazo restante                              | RNF           | 00010        | Baixo   | Média      | Baixo |
| 00110               | O software deve ser capaz de filtrar as tarefas a serem importadas                                 | RF            | 00101        | Médio   | Média      | Médio |
| 01000               | O software deve ser capaz de exibir o histórico das últimas tarefas completadas                    | RF            | 00000        | Baixo   | Baixa      | Baixo |