## Índice

1. Informações sobre os [modelos de dados](https://github.com/hbolzan/feiras-livres/wiki/Modelo-de-Dados)
2. Recursos - Informações e exemplos
   * [Endpoint /feiras/](https://github.com/hbolzan/feiras-livres/wiki/Recursos:Feiras)
   * [Endpoint /feiras/:id/](https://github.com/hbolzan/feiras-livres/wiki/Recursos:Feiras:Id)
   * [Endpoint /feiras/busca/](https://github.com/hbolzan/feiras-livres/wiki/Recursos:Feiras:Busca)

## Informações sobre o código

* Script de importação de dados: [`feira/management/commands/importar_feiras.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/management/commands/importar_feiras.py)
* Definição dos modelos de dados: [`feira/models.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/models.py)
* Definição de rotas
   * Rotas base: [`feiras_livres/urls.py`](https://github.com/hbolzan/feiras-livres/blob/master/feiras_livres/urls.py)
   * Rotas da aplicação _feira_: [`feira/urls.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/urls.py)
* Views da API: [`feira/views.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/views.py)
* Testes
   * Endpoint `/feiras/`: [`feira/tests_modules/feiras_tests.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/tests_modules/feiras_tests.py), [`feira/tests_data/feiras_data.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/tests_data/feiras_data.py)
   * Endpoint `/feiras/:id/`: [`feira/tests_modules/feira_tests.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/tests_modules/feira_tests.py)
   * Endpoint `/feiras/busca/`: [`feira/tests_modules/feiras_busca_tests.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/tests_modules/feiras_busca_tests.py), [`feira/tests_data/feiras_busca_data.py`](https://github.com/hbolzan/feiras-livres/blob/master/feira/tests_data/feiras_busca_data.py)


[``]()
