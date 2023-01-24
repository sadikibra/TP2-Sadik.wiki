# Índice

1. [Introdução ao Projeto](https://github.com/sadikibra/TP2-Sadik/wiki#introdu%C3%A7%C3%A3o-ao-projeto)

2. [Objetivos do Projeto](https://github.com/sadikibra/TP2-Sadik/wiki#objetivos-do-nosso-projeto)

3. [Git Guide](https://github.com/sadikibra/TP2-Sadik/wiki#git-guide)

4. [User Guide **Python**](https://github.com/sadikibra/TP2-Sadik/wiki#user-guide-python)

5. [Cheat Sheets](https://github.com/sadikibra/TP2-Sadik/wiki#cheat-sheets)

# Introdução ao Projeto

O projeto _Espetacular_ é um software cujo propósito é gerir e guardar localmente qualquer criação de espetáculos, clientes e bilhetes de modo a facilitar o acesso de tais dados. O mesmo foi hospedado no [**Github**](https://github.com/sadikibra/TP2-Sadik.git).
É através do terminal que o utilizador consegue ter acesso ás diferentes features do nosso menu, com um guia de utilização próximo do fim desta **Wiki**.
A língua utilizada para a realização do software foi **Python**,e para correr o código basta possuir a extensão **Python** no **SO** para executar e começar a trabalhar com o nosso **Software**.

# Objetivos do nosso projeto

* Trabalhar nas user stories defenidas no Trello;
* Familiarizar-nos com o git e as suas várias utilizações;
* Utilizar o Sphinx de modo a criar uma documentação automática do nosso código-fonte;
* Criar e escrever uma wiki com toda a informação do nosso projeto de forma legível e acessível a todos os interessados;
* A criação de um software que deixe todos os incluidos orgulhosos.

# Git Guide
Existem 3 arquivos principais no repositório, a pasta **src** contendo todo o código do projeto, a pasta **doc** contendo a documentação automática para projetos criados com sphinx e o arquivo **readme.md** , que contém o título, a versão e o autor do item.

Na pasta **src**, estão 6 ficheiros executáveis .py:

1.  **main.py** contém o código "essencial" do projeto, a interface de "menu" e importa o código dos outros ficheiros, sendo este o código utilizado para correr a nossa interface e software.

2.  **espetaculos.py** contém a função de criar novos espetáculos numa lista.

3.  **io_ficheiros.py** contém as funções de ler e guardar ficheiros. 

4.  **io_terminal.py** contém a função de criar uma lista com valores e atributos.

5.  **clientes.py** contém a função de criar clientes numa lista.

6.  **lotacao.py** contém a função que permite ver a lotação das salas de espétaculo (feature requesitada por um dos clientes do nosso Software).

# User Guide **Python**

Ao correr o código do executável **main.py** o utilizador terá acesso a todas as features do nosso menu,e o propósito deste guia é ajudar o utilizador a entender e facilitar o uso da nossa interface.
Decidimos que para facilidade de criação de bilhetes incrementar um ID ao espetáculo e ao utilizador quando ambos sao registados, começando apartir do 0.


* **en**: Insere um novo espetáculo na lista. É necessário escrever o nome do espetáculo e da localização para o mesmo ficar registado.
* **cn**: Insere um novo utilizador na lista. É necessário escrever o nome do cliente e um e-mail para o mesmo ser registrado.
* **bn**: Feature que permite associar um bilhete a um utilizador interligando o id do espetáculo e do utilizador.
* **el**: Faz aparecer uma lista com todos os espetáculos inseridos previamente.
* **cl**: az aparecer uma lista com todos os cliente inseridos previamente.
* **bl**: Aparece a lista com todos os bilhetes já registados
* **ls**: Permite ao utilizador verificar o nr de lugares disponiveis em cada sala de espetáculo
* **g**:  Guarda os dados inseridos.
* **c**:  Carrega todos os dados previamente inseridos.
* **x**:  Encerra o programa.

# Cheat Sheets

* [**Git Cheat Sheet**](https://education.github.com/git-cheat-sheet-education.pdf)

* [**Sphinx Cheat Sheet**](https://sphinx-tutorial.readthedocs.io/cheatsheet/)

# Fim

Agradecemos imenso pelo tempo disponibilizado para ler a nossa wiki.


**Sadik Guerreiro Ibrahim**


