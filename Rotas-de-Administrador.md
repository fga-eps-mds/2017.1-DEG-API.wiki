# Rotas de Administrador

* `/api`
  * [`/administrators`](#) - Rota de acesso para os administradores
     * [`/`](https://github.com/fga-gpp-mds/2017.1-DEG-API/wiki/Rotas-de-Administrador#lista-todos-os-administradores-get) - Lista todos os administradores (GET)
     * [`/:registration`](https://github.com/fga-gpp-mds/2017.1-DEG-API/wiki/Rotas-de-Administrador#lista-um-administrador-get) - Lista um administrador (GET)
     * [`/`](https://github.com/fga-gpp-mds/2017.1-DEG-API/wiki/Rotas-de-Administrador#criar-um-administrador-post) - Cria um administrador (POST)
     * [`/:registration`](https://github.com/fga-gpp-mds/2017.1-DEG-API/wiki/Rotas-de-Administrador#edita-um-administrador-put) - Edita um administrador (PUT)
     * [`/:registration`](https://github.com/fga-gpp-mds/2017.1-DEG-API/wiki/Rotas-de-Administrador#deleta-um-administrador-delete) - Deleta um administrador (DELETE)

## Lista todos os administradores (GET)
Envia uma requisição `GET` para a rota `/api/administrators`

### Exemplo de resposta

```json
[
  {
    "email": "jake@thedog.Ooo",
    "name": "Jake, The Dog",
    "password": "Pb1234567",
    "registration": "87654321"
  },
  {
    "email": "marcy@vamp.ooo",
    "name": "Marceline",
    "password": "Pb1234567",
    "registration": "12345678"
  }, ...
]
```

## Lista um administrador (GET)
Envia uma requisição `GET` para a rota `/api/administrators/:registration`   

### Exemplo de uso
Envia requisição `GET` para `/api/administrators/12345678`

### Exemplo de resposta
```json
{
  "email": "marcy@vamp.ooo",
  "name": "Marceline",
  "password": "Pb1234567",
  "registration": "12345678"
}
```

## Criar um administrador (POST)
Envia uma requisição `POST` para a rota `/api/administrators`, com um `body` contendo 'administrator' dados necessários.

### Exemplo de uso    
Envia uma requisição `POST` para `/api/administrators` com body:

_*Body*_
```json
{
  "administrator": {
    "email": "marcy@vamp.ooo",
    "password": "Pb1234567",
    "registration": "543221",
    "name": "Marceline"
  }
}
```

### Exemplo de resposta
```json
{
  "result": {
    "email": "marcy@vamp.ooo",
    "password": "Pb1234567",
    "registration": "543221",
    "name": "Marceline"
  },
  "success": true
}
```

## Edita um administrador (PUT)
Envia uma requisição `PUT` para a rota `/api/administrators/:registration`, com um `body` contendo 'administrator' dados necessários.
 

### Exemplo de uso
Envia requisição `PUT` para `/api/administrators/543221` com body:

_*Body*_
```json
{
  "administrator": {
    "email": "marcy@vamp.nightosphere"
  }
}
```

### Exemplo de resposta
```json
{
  "result": {
    "email": "marcy@vamp.nightosphere",
    "name": "Marceline",
    "password": "Pb1234567",
    "registration": "543221"
  },
  "old": {
    "email": "marcy@vamp.ooo",
    "name": "Marceline",
    "password": "Pb1234567",
    "registration": "543221"
  },
  "success": true
}
```

## Deleta um administrador (DELETE)
Envia uma requisição `DELETE` para a rota `/api/administrators/:registration`   

### Exemplo de uso
Envia requisição `DELETE` para `/api/administrators/12345678`

### Exemplo de resposta
```json
{
  "result": {
    "isFulfilled": false,
    "isRejected": false
  },
  "success": true
}
```