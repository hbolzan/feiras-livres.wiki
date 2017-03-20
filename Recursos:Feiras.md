# Recurso /feiras/

## URL
```
/api/v1.0/feiras/
```
## Método GET
Retorna a lista completa de feiras. Os campos normalizados `distrito` e `subprefeitura` são exibidos como `distrito_id`, `distrito_nome`, `subprefeitura_id` e `subprefeitura_nome`.

```
{
  "count": 880,
  "results": [
    {
      "distrito_nome": "VILA FORMOSA",
      "referencia": "TV RUA PRETORIA",
      "regiao_5": "Leste",
      "longitude": "-46550164",
      "area_ponderacao": "3550308005040",
      "nome": "VILA FORMOSA",
      "bairro": "VL FORMOSA",
      "subprefeitura_id": 26,
      "logradouro": "RUA MARAGOJIPE",
      "setor_censitario": "355030885000091",
      "numero": "S/N",
      "distrito_id": 87,
      "registro": "4041-0",
      "regiao_8": "Leste 1",
      "latitude": "-23558733",
      "id": 1,
      "subprefeitura_nome": "ARICANDUVA-FORMOSA-CARRAO"
    },

    ...
    ...
    ...

  ]
}
```

## Método POST
Adiciona uma feira. 

* **Requisição:** Os dados devem ser enviados em formato JSON no corpo da requisição.
* **Reposta:** Retorna o registro adicionado (status 200) ou mensagem de erro (status 500).

Regras para adição de dados:
* O campo `referencia` não é obrigatório.
* O campo `id` é facultativo. Se não for informado, o registro será adicionado com um id sequencial gerado pelo banco de dados. Se o id for informado, não pode existir na tabela de feiras. Caso já exista um registro com o id informado, a resposta terá status 500 e o seguinte corpo:
   ```
   {
     "status": 500,
     "message": "O id informado já existe no cadastro de feiras"
   }
   ```
* Os campos `distrito_nome` e `subprefeitura_nome` não precisam ser informados se os respectivos campos `_id` (`distrito_id` e `subprefeitura_id`) corresponderem a entidades já cadastradas. 

   Para cadastrar uma nova entidade relacionada, basta informar os novos `_id` e `_nome`. 

   Se o `_id` informado corresponder a uma entidade já cadastrada e `_nome` informado for diferente do nome da entidade cadastrada, será retornado um erro (detalhe no tópico 'Exemplos').

## Exemplos
### Nova feira com id definido
Neste exemplo, os nomes de distrito e subprefeitura não são informados porque já existem nas respectivas tabelas relacionadas.

__Método__: POST

__URL__: `/api/v1.0/feiras/`

__Corpo da requisição__
   ```
   {
     "id": 2001,
     "longitude": "-46550164",
     "latitude": "-23558733",
     "setor_censitario": "355030885000091",
     "area_ponderacao": "3550308005040",
     "distrito_id": 87,
     "subprefeitura_id": 26,
     "regiao_5": "Leste",
     "regiao_8": "Leste 1",
     "nome": "V. FORMOSA",
     "registro": "4041-0",
     "logradouro": "RUA MARAGOJIPE",
     "numero": "S/N",
     "bairro": "VL FORMOSA",
     "referencia": "TV RUA PRETORIA"
   }
   ```

__Corpo da resposta__
   ```
   {
     "count": 1,
     "results": [
       {
         "distrito_nome": "VILA FORMOSA",
         "referencia": "TV RUA PRETORIA",
         "regiao_5": "Leste",
         "longitude": "-46550164",
         "area_ponderacao": "3550308005040",
         "nome": "V. FORMOSA",
         "bairro": "VL FORMOSA",
         "subprefeitura_id": 26,
         "logradouro": "RUA MARAGOJIPE",
         "setor_censitario": "355030885000091",
         "numero": "S/N",
         "distrito_id": 87,
         "registro": "4041-0",
         "regiao_8": "Leste 1",
         "latitude": "-23558733",
         "id": 2001,
         "subprefeitura_nome": "ARICANDUVA-FORMOSA-CARRAO"
       }
     ]
   }
   ```

***

### Adição inválida
Neste exemplo, é feita uma tentativa de adição de uma feira com um distrito existente, usando um nome diferente.

__Método__: POST

__URL__: `/api/v1.0/feiras/`

__Corpo da requisição__
   ```
   {
     "longitude": "-46550164",
     "latitude": "-23558733",
     "setor_censitario": "355030885000091",
     "area_ponderacao": "3550308005040",
     "distrito_id": 87,
     "distrito_nome": "TESTE",
     "subprefeitura_id": 26,
     "regiao_5": "Leste",
     "regiao_8": "Leste 1",
     "nome": "V. FORMOSA",
     "registro": "4041-0",
     "logradouro": "RUA MARAGOJIPE",
     "numero": "S/N",
     "bairro": "VL FORMOSA",
     "referencia": "TV RUA PRETORIA"
   }
   ```

__Corpo da resposta__
   ```
   {
     "status": 500,
     "message": "Já existe distrito código 87 com nome diferente do informado"
   }
   ```
