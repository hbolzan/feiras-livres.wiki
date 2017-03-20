# Recurso /feiras/busca/

O recurso de busca faz pesquisas simples e compostas. A pesquisa é feita em qualquer parte do texto não diferencia letras maiúsculas e minúsculas.

## URL
```
/api/v1.0/feiras/busca/
```

## Método GET
Os parâmetros da pesquisa devem ser passados como parâmetros da URL. Retorna o resultado da pesquisa.

### Parâmetros aceitos
* distrito
* regiao_5
* nome
* bairro
* operador [__and__, or]

## Exemplos
### Pesquisa simples por bairro

__Método__: GET

__URL__: `/api/v1.0/feiras/busca/?bairro=perdizes`

__Corpo da resposta__
```
{
  "count": 2,
  "results": [
    {
      "distrito_nome": "PERDIZES",
      "referencia": "PONTF.UNIVERSIDADE CATOLICA",
      "regiao_5": "Oeste",
      "longitude": "-46673057",
      "area_ponderacao": "3550308005026",
      "nome": "ALTO DAS PERDIZES",
      "bairro": "PERDIZES",
      "subprefeitura_id": 8,
      "logradouro": "RUA MIN GODOY",
      "setor_censitario": "355030860000031",
      "numero": "1261.000000",
      "distrito_id": 61,
      "registro": "3008-2",
      "regiao_8": "Oeste",
      "latitude": "-23539369",
      "id": 9,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "PERDIZES",
      "referencia": "RUA JOAO RAMALHO",
      "regiao_5": "Oeste",
      "longitude": "-46671916",
      "area_ponderacao": "3550308005026",
      "nome": "JOAO RAMALHO",
      "bairro": "PERDIZES",
      "subprefeitura_id": 8,
      "logradouro": "RUA AIMBERE C CAIUBI",
      "setor_censitario": "355030860000051",
      "numero": "401.000000",
      "distrito_id": 61,
      "registro": "5010-5",
      "regiao_8": "Oeste",
      "latitude": "-23539535",
      "id": 414,
      "subprefeitura_nome": "LAPA"
    }
  ]
}
```

***

### Pesquisa composta por bairro __E__ distrito 

Se o operador não for informado, é utilizado __and__ por padrão.

__Método__: GET

__URL__: `/api/v1.0/feiras/busca/?bairro=lapa&distrito=lapa`

__Corpo da resposta__
```
{
  "count": 3,
  "results": [
    {
      "distrito_nome": "LAPA",
      "referencia": "COLEGIO SALESIANO",
      "regiao_5": "Oeste",
      "longitude": "-46717696",
      "area_ponderacao": "3550308005059",
      "nome": "PIO XI",
      "bairro": "ALTO DA LAPA",
      "subprefeitura_id": 8,
      "logradouro": "RUA SALES JUNIOR",
      "setor_censitario": "355030848000052",
      "numero": "555.000000",
      "distrito_id": 48,
      "registro": "4028-2",
      "regiao_8": "Oeste",
      "latitude": "-23530893",
      "id": 341,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "RUA WILLIAN SPEERS",
      "regiao_5": "Oeste",
      "longitude": "-46700139",
      "area_ponderacao": "3550308005058",
      "nome": "CENTRAL PARK LAPA",
      "bairro": "LAPA DE BAIXO",
      "subprefeitura_id": 8,
      "logradouro": "RUA DOM ROMEU ALBERTI",
      "setor_censitario": "355030848000030",
      "numero": "",
      "distrito_id": 48,
      "registro": "7390-3",
      "regiao_8": "Oeste",
      "latitude": "-23518050",
      "id": 719,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "RUA AFONSO SARDINHA",
      "regiao_5": "Oeste",
      "longitude": "-46709157",
      "area_ponderacao": "3550308005058",
      "nome": "ALTO DA LAPA",
      "bairro": "ALTO DA LAPA",
      "subprefeitura_id": 8,
      "logradouro": "RUA DOM JOAO V C SACADURA CABRAL",
      "setor_censitario": "355030848000058",
      "numero": "85.000000",
      "distrito_id": 48,
      "registro": "5030-0",
      "regiao_8": "Oeste",
      "latitude": "-23520173",
      "id": 845,
      "subprefeitura_nome": "LAPA"
    }
  ]
}
```

***

### Pesquisa composta por bairro __OU__ distrito 

__Método__: GET

__URL__: `/api/v1.0/feiras/busca/?bairro=lapa&distrito=lapa&operador=or`

__Corpo da resposta__
```
{
  "count": 9,
  "results": [
    {
      "distrito_nome": "LAPA",
      "referencia": "RUA AURELIA",
      "regiao_5": "Oeste",
      "longitude": "-46701045",
      "area_ponderacao": "3550308005059",
      "nome": "VILA ROMANA",
      "bairro": "VL ROMANA",
      "subprefeitura_id": 8,
      "logradouro": "RUA SEPETIBA",
      "setor_censitario": "355030848000044",
      "numero": "510.000000",
      "distrito_id": 48,
      "registro": "3019-8",
      "regiao_8": "Oeste",
      "latitude": "-23532750",
      "id": 194,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "INDUSTRIA SOFUNGE",
      "regiao_5": "Oeste",
      "longitude": "-46720069",
      "area_ponderacao": "3550308005058",
      "nome": "VILA ANASTACIO",
      "bairro": "VL ANASTACIO",
      "subprefeitura_id": 8,
      "logradouro": "RUA BARTOLOMEU BUENO",
      "setor_censitario": "355030848000130",
      "numero": "161.000000",
      "distrito_id": 48,
      "registro": "3034-1",
      "regiao_8": "Oeste",
      "latitude": "-23515265",
      "id": 260,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "ALTO DE PINHEIROS",
      "referencia": "AV.DIOGENES RIBEIRO DE LIMA",
      "regiao_5": "Oeste",
      "longitude": "-46716171",
      "area_ponderacao": "3550308005106",
      "nome": "DARDANELOS",
      "bairro": "LAPA",
      "subprefeitura_id": 11,
      "logradouro": "RUA DARDANELOS",
      "setor_censitario": "355030802000064",
      "numero": "306.000000",
      "distrito_id": 2,
      "registro": "6064-0",
      "regiao_8": "Oeste",
      "latitude": "-23538048",
      "id": 264,
      "subprefeitura_nome": "PINHEIROS"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "COLEGIO SALESIANO",
      "regiao_5": "Oeste",
      "longitude": "-46717696",
      "area_ponderacao": "3550308005059",
      "nome": "PIO XI",
      "bairro": "ALTO DA LAPA",
      "subprefeitura_id": 8,
      "logradouro": "RUA SALES JUNIOR",
      "setor_censitario": "355030848000052",
      "numero": "555.000000",
      "distrito_id": 48,
      "registro": "4028-2",
      "regiao_8": "Oeste",
      "latitude": "-23530893",
      "id": 341,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "RUA CATAO",
      "regiao_5": "Oeste",
      "longitude": "-46700059",
      "area_ponderacao": "3550308005058",
      "nome": "LAPA",
      "bairro": "VL ROMANA",
      "subprefeitura_id": 8,
      "logradouro": "RUA FABIA C AURELIA",
      "setor_censitario": "355030848000012",
      "numero": "701.000000",
      "distrito_id": 48,
      "registro": "1004-9",
      "regiao_8": "Oeste",
      "latitude": "-23526596",
      "id": 479,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "RUA WILLIAN SPEERS",
      "regiao_5": "Oeste",
      "longitude": "-46700139",
      "area_ponderacao": "3550308005058",
      "nome": "CENTRAL PARK LAPA",
      "bairro": "LAPA DE BAIXO",
      "subprefeitura_id": 8,
      "logradouro": "RUA DOM ROMEU ALBERTI",
      "setor_censitario": "355030848000030",
      "numero": "",
      "distrito_id": 48,
      "registro": "7390-3",
      "regiao_8": "Oeste",
      "latitude": "-23518050",
      "id": 719,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "VESPASIANO E JESUINO BANDEIRA",
      "regiao_5": "Oeste",
      "longitude": "-46694256",
      "area_ponderacao": "3550308005059",
      "nome": "AGUA BRANCA",
      "bairro": "VL ROMANA",
      "subprefeitura_id": 8,
      "logradouro": "RUA SILVEIRA RODRIGUES C/ MARIO",
      "setor_censitario": "355030848000070",
      "numero": "38.000000",
      "distrito_id": 48,
      "registro": "5025-3",
      "regiao_8": "Oeste",
      "latitude": "-23532317",
      "id": 769,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "RUA AFONSO SARDINHA",
      "regiao_5": "Oeste",
      "longitude": "-46709157",
      "area_ponderacao": "3550308005058",
      "nome": "ALTO DA LAPA",
      "bairro": "ALTO DA LAPA",
      "subprefeitura_id": 8,
      "logradouro": "RUA DOM JOAO V C SACADURA CABRAL",
      "setor_censitario": "355030848000058",
      "numero": "85.000000",
      "distrito_id": 48,
      "registro": "5030-0",
      "regiao_8": "Oeste",
      "latitude": "-23520173",
      "id": 845,
      "subprefeitura_nome": "LAPA"
    },
    {
      "distrito_nome": "LAPA",
      "referencia": "E FELIX DOS SANTOS",
      "regiao_5": "Oeste",
      "longitude": "-46703850",
      "area_ponderacao": "3550308005059",
      "nome": "VILA IPOJUCA",
      "bairro": "VL IPOJUCA",
      "subprefeitura_id": 8,
      "logradouro": "RUA SALVADOR CARUSO",
      "setor_censitario": "355030848000122",
      "numero": "705.000000",
      "distrito_id": 48,
      "registro": "6025-9",
      "regiao_8": "Oeste",
      "latitude": "-23536603",
      "id": 850,
      "subprefeitura_nome": "LAPA"
    }
  ]
}
```
