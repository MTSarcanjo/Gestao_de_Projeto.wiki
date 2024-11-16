![Imagem casos de uso](https://github.com/MTSarcanjo/Gestao_de_Projeto/blob/main/Casos_de_uso.PNG)

|UC ID |Tipo de interação| Regras de negócio| Entidades | Tipos de manipulação| Total PNAs| Coeficiente| PA| DA| PUC|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|UC1:Empréstimo online| 6 (1 + 2 + 3) | 1:Cliente pré-cadastrado| 1:Empréstimo | 2:Criar | 10 | 0,5 | 5 | 32 | 4,4|
|UC 2:Ler livro (digital ou fisicamente)| 5 (2 + 3) | 1:Ter o livro disponível | 1:Livro | 1:Ler | 8 | 0,5 | 4 | 32 | 3,5|
|UC 3:Cadastro de usuário| 5 (2 + 3) | 1:Cliente para disponibilizar informações do cadastro | 1:Ler | 2:Criar | 9 | 0,5 | 4,5 | 32 | 4|
|UC4:Empréstimo do livro físico | 5 (2 + 3) | 1:Possuir o livro disponível para empréstimo | 1:Livro | 2: Criar | 9 | 0,5 | 4,5 | 32 | 4|
|UC5:Pesquisar livro | 5 (2 + 3) | 1:Livro pré-cadastrado no sistema | 1:Livro | 1:Cliente | 8 | 0,5 | 4 | 32 | 3,5|
|UC6:Verificação de histórico | 5 (2 + 3) | 1:Livro pré-cadastrado no sistema | 1:Livro | 1:Ler | 8 | 0,5 | 4 | 32 | 3,5|

**Total de PUC’s: 22,9**


## Detalhar para cada caso de uso:

**UC 1: Empréstimo online**
Tipo de interação: 6 (1 + 2 + 3) – API para integrar a plataforma com a base de dados, se tem o livro disponível para empréstimo e reduzir a quantidade de livros disponíveis assim que realizado o empréstimo. Rede para que o cliente possa “conversar” com a base e atualizar o status do livro (-1 livro disponível). Interface para que o usuário possa realizar o empréstimo. <br>
Regras de Negócio: Cliente pré-cadastrado <br>
Entidades: Livro, empréstimo <br>
Tipo de manipulação: Criar

**UC 2: Ler livro**
Tipo de interação: 5 (2 + 3) – Rede para o usuário se conectar na plataforma e ler o livro digitalmente.
Interface para que ele possa selecionar e ler o livro escolhido, ou realizar a consulta do livro físico. <br>
Regras de Negócio: Possuir o livro disponível para leitura / Possuir algum aparelho disponível para a leitura
digital do livro <br>
Entidades: Livro <br>
Tipo de manipulação: Ler

**UC 3: Cadastro**
Tipo de interação: 5 (2 + 3) – Rede para cadastrar o usuário e ele poder acessar de qualquer lugar a
plataforma. Interface para que o funcionário possa realizar o cadastro do cliente. <br>
Regras de Negócio: Sistema disponível para cadastro do cliente. <br>
Entidades: Cliente <br>
Tipo de manipulação: Criar

**UC 4: Empréstimo físico**
Tipo de interação: 5 (2 + 3) – Rede para atualizar o status daquele livro (terá um livro a menos disponível).
Interface para que o funcionário possa informar que àquele livro foi emprestado para o cliente x. <br>
Regras de Negócio: Possuir o livro disponível para empréstimo <br>
Entidades: Livro, empréstimo <br>
Tipo de manipulação: Criar

**UC 5: Pesquisar livro**
Tipo de interação: 5 (2 + 3) – Rede para verificar na base de dados o livro pesquisado. Interface para que o
funcionário possa verificar as informações que constam referente a aquele livro. <br>
Regras de Negócio: Sistema disponível para pesquisa / Possuir o livro na base de dados de
livros  <br>
Entidades: Livro <br>
Tipo de manipulação: Ler

**UC 6: Verificação de histórico**
Tipo de interação: 5 (2 + 3) – Rede verificar no banco além do livro, o histórico completo de utilização do
livro específico. Interface para que o funcionário visualize todo o histórico do livro de forma mais amigável. <br>
Regras de Negócio: Possuir o livro disponível para empréstimo <br>
Entidades: Livro <br>
Tipo de manipulação: Ler

PUC total: 22,9 <br>
Esforço total -> 22,9 * 20 = 458 h/puc <br>
Dias de trabalho -> tHoras / (tEquipe*tHorasTrabalho): <br>
458 / (1*8) = 58 dias <br>
Preço por pessoa/equipe: 37.120
