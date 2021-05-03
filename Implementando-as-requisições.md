Todas as requisições às informações do GSN devem possuir um header Authorization com o respectivo token.

Abaixo exemplo da requisição do token

```http
POST https://auth.aclti.com.br/connect/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

client_id=demo_client
&client_secret=demoC@123#!
&grant_type=password
&username=11111111111111
&password=''
&scope=sn dec
&role=sn-contrib
&name=Usuário Teste
&cnpjs=11111111111111
```

Ao requisitar o token, o mesmo é retornado em response.body.access_token, esse valor deve ser passado junto ao header Authorization. Os endpoints abaixo são do ambiente de treinamento.

Exemplo de consulta as divergências do contribuinte:

```http
GET https://simplesnacional-treinamento.aclti.com.br/api/fiscalizacao/potenciais/enquadramentos?cnpj=11111111111111&tipo=4&status=1&divergente=true
Authorization: Bearer {{response.body.access_token}}
```

Ou para buscar as mensagens não lidas do DEC para o contribuinte:

```http
GET https://decv2-treinamento.aclti.com.br/api/mensagens?naoLidas=true
Authorization: Bearer {{response.body.access_token}}
```