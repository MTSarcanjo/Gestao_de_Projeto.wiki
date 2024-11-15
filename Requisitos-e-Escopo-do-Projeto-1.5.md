## Coletar Requisitos do Projeto
### HISTÓRIAS DE USUÁRIO
| ID | Descrição de Histórias|
| --- | --- |
| H1 | Como bibliotecário, posso buscar os clientes pelo CPF, e verificar pendências (livros emprestados, cadastro atualizado, entre outros).|
| H2 | Como bibliotecário, posso realizar buscas de livros e resgatar a quantidade total e disponível para uso.|
| H3 | Como cliente, posso pesquisar os livros (pelo nome do autor, nome do livro, versões diferentes, categoria) e solicitar, caso disponível, o empréstimo do livro.|
| H4 | Como cliente, quero poder escolher qualquer livro para ler digitalmente dentro das dependências da biblioteca.|
| H5 | Como bibliotecário, gostaria de puxar o histórico de todos os livros emprestados e quem foi que pegou.|
| H6 | Como bibliotecário, gostaria de poder cadastrar os clientes/atualizar se necessário.|

### CRITÉRIOS DE ACEITE DAS HISTÓRIAS
| ID | Critério de aceite|
| --- | --- |
| H1 | Entrar no sistema, acessar área de clientes e pesquisar pelo CPF. Aparecer dados do cliente especificado.|
| H2 | Ir para a parte de livros, pesquisar pelo livro/categoria e mostrar todas as informações referente a ele e a quantidade de livros disponíveis.|
| H3 | Entrar com sua conta na plataforma, pesquisar livro que desejar. Deverá aparecer as informações do livro e se está disponível para empréstimo.|
| H4 | Entrar na plataforma, pesquisar livro desejado, abrir o livro digitalmente no local.|
| H5 | Abrir no sistema a aba de histórico e pesquisar pelo livro ou por pessoa. Deverá aparecer os empréstimos referente à aquele livro ou a pessoa pesquisada.|
| H6 | Ir em cadastro no sistema, e solicitar as informações necessárias para o cadastro. ao cliente, preencher e finalizar.|

### REQUIISTOS NÃO FUNCIONAIS
| ID | Descrição|
| --- | --- |
| RNF1 | Disponibilização da plataforma 24x7|
| RNF2 | Garantir a integridade dos dados dos clientes e funcionários|
| RNF3 | Integração com um banco de dados relacional, MySQL por exemplo|
| RNF4 | Integração com o serviço Readium (Extensão de Código aberto que permite visualizar livros)|

## Definir Escopo do Projeto
### BACKLOG INICIAL DO PRODUTO
|ID | Descrição de Histórias | Funcionalidades | Priorização|
| --- | --- | --- | --- |
|H1| Como bibliotecário, posso buscar os clientes pelo CPF, e verificar pendências (livros emprestados, cadastro atualizado, entre outros) | Buscar cliente | Média|
|H2| Como bibliotecário, posso realizar buscas de livros e resgatar a quantidade total e disponível para uso/empréstimo | Buscar livros | Alta|
|H3| Como cliente, posso pesquisar os livros e solicitar, caso disponível, o empréstimo do livro | Solicitar empréstimo | Muito Alta|
|H4| Como cliente, quero poder escolher qualquer livro para ler digitalmente dentro das dependências da biblioteca | Leitura digital | Muito Alta|
|H5| Como bibliotecário, gostaria de  puxar o histórico de todos os livros emprestados e quem foi que pegou | Buscar histórico de empréstimo| Alta|
|H6| Como bibliotecário, gostaria de poder cadastrar os clientes/atualizar se necessário | Cadastro/atualização de cliente | Muito Alta|