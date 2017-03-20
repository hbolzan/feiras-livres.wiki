Para a importação da planilha de feiras para o banco de dados, foi feita a normalização de distritos e subprefeituras. Essa normalização foi feita com o objetivo de evitar conflitos entre códigos e descrições dessas entidades durante as operações de inserção e alteração de dados. Para melhor legibilidade, os nomes de campos foram alterados.

No código, a definição dos modelos de dados é feita em [`feira/models.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/models.py).

Abaixo, segue a descrição simplificada dos modelos de dados.
***

#### distrito
* codigo
* nome

***

#### subprefeitura
* codigo
* nome

***

#### feira
* id 
* longitude 
* latitude
* setor_censitario
* area_ponderacao
* distrito - chave estrangeira para a tabela distrito
* subprefeitura - chave estrangeira para a tabela subprefeitura
* regiao_5
* regiao_8
* nome
* registro
* logradouro
* numero
* bairro
* referencia 

***

