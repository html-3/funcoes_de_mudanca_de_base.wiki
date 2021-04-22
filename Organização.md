O código atual está bem desorganizado. A intenção é separar as funções e operações em uma pasta, colocar a configuração do menu em outra e deixar apenas o `run.py` fora. Isto seria mais intuitivo e permitira programadores mais experientes de encontrar as funções que desejam utilizar para seus interesses individuais, além de permitir uma melhor manutenção do código.

Mais adiante até podem ser separados as funções de mudança de base das operações, pensando bem.

Existe um documento `README.md` para registrar as implementações atuais e as futuras, basicamente uma *lista de fazeres*.

O objetivo é o seguinte:

    > funcoes_de_mudanca_de_base
        > operacoes
            > dec2bin.py
            > dec2hex.py
            > x2y.py 
        > menu
            > menu.py
            > intread.py

        > run.py
        > README.md

        > outros
            > decimal_binário.py
            > decimal_hexadecimal.py