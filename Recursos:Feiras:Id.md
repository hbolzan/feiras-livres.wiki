# Recurso /feiras/:id/

## URL
```
/api/v1.0/feiras/:id/
```
## Método GET
Retorna o registro da feira correspondente ao id informado ou um erro 404 se o id não existir.

## Método DELETE
Exclui o registro da feira correspondente ao id informado. Retorna status 200 com mensagem de confirmação ou um erro 404 se o id não existir.

## Método PATCH / PUT
Altera os dados da feira correspondente ao id informado. Retorna status 200 e novo registro no corpo da resposta ou erro 404 se o id não existir. Somente os campos com alterações precisam ser enviados no corpo da requisição.

Nesta API o método PUT é apenas um alias para o método PATCH. Ambos funcionam exatamente da mesma forma.

## Exemplos
### Lendo um registro de feira

__Método__: GET

__URL__: `/api/v1.0/feiras/123/`

__Status da resposta__: 200

__Corpo da resposta__
```
{
  "count": 1,
  "results": [
    {
      "distrito_nome": "PARQUE DO CARMO",
      "referencia": "RUA CONFISSAO",
      "regiao_5": "Leste",
      "longitude": "-46453196",
      "area_ponderacao": "3550308005205",
      "nome": "JARDIM HELIAN",
      "bairro": "JARDIM HELIAN",
      "subprefeitura_id": 27,
      "logradouro": "RUA MANOEL BACELAR",
      "setor_censitario": "355030857000041",
      "numero": "",
      "distrito_id": 58,
      "registro": "6173-5",
      "regiao_8": "Leste 2",
      "latitude": "-23575272",
      "id": 123,
      "subprefeitura_nome": "ITAQUERA"
    }
  ]
}
```

***

### Tentativa de consulta de um id não cadastrado

__Método__: GET

__URL__: `/api/v1.0/feiras/12345/`

__Status da resposta__: 404

__Corpo da resposta__
```
{
  "status": 404,
  "message": "O ID solicitado não existe no cadastro de feiras"
}
```

***

### Exclusão de registro

__Método__: DELETE

__URL__: `/api/v1.0/feiras/99/`

__Status da resposta__: 200

__Corpo da resposta__
```
{
  "status": 200,
  "message": "Feira 99 removida com sucesso"
}
```

***

### Alteração de registro

__Método__: PATCH

__URL__: `/api/v1.0/feiras/1/`

__Corpo da requisição__
```
{
  "nome": "ANTIGA VILA FORMOSA",
  "numero": "Sem Número"
}
```

__Status da resposta__: 200

__Corpo da resposta__
```
{
  "count": 1,
  "results": [
    {
      "distrito_nome": "VILA FORMOSA",
      "referencia": "ESQUINA TV RUA PRETORIA",
      "regiao_5": "Leste",
      "longitude": "-46550164",
      "area_ponderacao": "3550308005040",
      "nome": "ANTIGA VILA FORMOSA",
      "bairro": "VL FORMOSA",
      "subprefeitura_id": 26,
      "logradouro": "RUA MARAGOJIPE",
      "setor_censitario": "355030885000091",
      "numero": "Sem Número",
      "distrito_id": 87,
      "registro": "4041-0",
      "regiao_8": "Leste 1",
      "latitude": "-23558733",
      "id": 1,
      "subprefeitura_nome": "ARICANDUVA-FORMOSA-CARRAO"
    }
  ]
}
```



