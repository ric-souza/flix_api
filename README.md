# Flix API

API REST fictícia para gerenciamento de um catálogo de filmes, desenvolvida com Django REST Framework. O projeto simula uma base simples de streaming/cinema, com cadastro de filmes, gêneros, atores e avaliações.

Este repositório faz parte do meu portfólio e tem como objetivo demonstrar a construção de uma API backend com autenticação JWT, permissões por usuário, relacionamentos entre entidades e endpoints de estatísticas.

## Tecnologias

- Python
- Django 6
- Django REST Framework
- Simple JWT
- SQLite
- Flake8

## Funcionalidades

- Autenticação com JWT.
- CRUD de gêneros.
- CRUD de atores.
- CRUD de filmes.
- CRUD de avaliações.
- Relacionamento entre filmes, gêneros e atores.
- Cálculo da média de avaliações por filme.
- Endpoint de estatísticas gerais do catálogo.
- Comando customizado para importar atores via CSV.
- Controle de permissões usando o sistema nativo do Django.

## Estrutura principal

```text
flix-api/
|-- app/              # Configurações principais do projeto Django
|-- authentication/   # Endpoints de autenticação JWT
|-- genres/           # App de gêneros
|-- actors/           # App de atores
|-- movies/           # App de filmes
|-- reviews/          # App de avaliações
|-- actors.csv        # Exemplo de arquivo para importação
|-- manage.py
`-- requirements.txt
```

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/flix-api.git
cd flix-api
```

### 2. Crie e ative o ambiente virtual

No Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

No Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

Para instalar também as dependências de desenvolvimento:

```bash
pip install -r requirements_dev.txt
```

### 4. Execute as migrações

```bash
python manage.py migrate
```

### 5. Crie um superusuário

```bash
python manage.py createsuperuser
```

### 6. Inicie o servidor

```bash
python manage.py runserver
```

A API ficará disponível em:

```text
http://127.0.0.1:8000/api/v1/
```

## Autenticação

A API utiliza JWT. Para obter um token, envie usuário e senha para:

```http
POST /api/v1/authentication/token/
```

Exemplo de corpo da requisição:

```json
{
  "username": "admin",
  "password": "sua_senha"
}
```

Exemplo de resposta:

```json
{
  "refresh": "token_refresh",
  "access": "token_access"
}
```

Depois, envie o token de acesso no header das requisições:

```http
Authorization: Bearer seu_token_access
```

Endpoints auxiliares:

```http
POST /api/v1/authentication/token/refresh/
POST /api/v1/authentication/token/verify/
```

## Endpoints

### Gêneros

```http
GET    /api/v1/genres/
POST   /api/v1/genres/
GET    /api/v1/genres/{id}/
PUT    /api/v1/genres/{id}/
PATCH  /api/v1/genres/{id}/
DELETE /api/v1/genres/{id}/
```

### Atores

```http
GET    /api/v1/actors/
POST   /api/v1/actors/
GET    /api/v1/actors/{id}/
PUT    /api/v1/actors/{id}/
PATCH  /api/v1/actors/{id}/
DELETE /api/v1/actors/{id}/
```

### Filmes

```http
GET    /api/v1/movies/
POST   /api/v1/movies/
GET    /api/v1/movies/{id}/
PUT    /api/v1/movies/{id}/
PATCH  /api/v1/movies/{id}/
DELETE /api/v1/movies/{id}/
```

### Avaliações

```http
GET    /api/v1/reviews/
POST   /api/v1/reviews/
GET    /api/v1/reviews/{id}/
PUT    /api/v1/reviews/{id}/
PATCH  /api/v1/reviews/{id}/
DELETE /api/v1/reviews/{id}/
```

### Estatísticas

```http
GET /api/v1/movies/stats/
```

Exemplo de resposta:

```json
{
  "total_movies": 10,
  "movies_by_genre": [
    {
      "genre__name": "Ação",
      "count": 4
    }
  ],
  "total_reviews": 25,
  "average_stars": 4.3
}
```

## Exemplos de payload

### Criar gênero

```json
{
  "name": "Drama"
}
```

### Criar ator

```json
{
  "name": "Keanu Reeves",
  "birthday": "1964-09-02",
  "nationality": "USA"
}
```

### Criar filme

```json
{
  "title": "Matrix",
  "genre": 1,
  "release_date": "1999-03-31",
  "actors": [1, 2],
  "resume": "Um hacker descobre a verdade sobre a realidade em que vive."
}
```

### Criar avaliação

```json
{
  "movie": 1,
  "stars": 5,
  "comment": "Excelente filme."
}
```

## Importação de atores via CSV

O projeto possui um comando customizado para importar atores a partir de um arquivo CSV.

Exemplo:

```bash
python manage.py import_actors actors.csv
```

O arquivo deve seguir o formato:

```csv
name,birthday,nationality
Keanu Reeves,1964-09-02,USA
Fernanda Montenegro,1929-10-16,BRAZIL
```

## Permissões

Os endpoints exigem autenticação e também verificam permissões do usuário com base no model acessado e no método HTTP utilizado:

- `GET`: permissão de visualização.
- `POST`: permissão de adição.
- `PUT` e `PATCH`: permissão de alteração.
- `DELETE`: permissão de exclusão.

Essas permissões podem ser gerenciadas pelo painel administrativo do Django.

## Regras de negócio

- A data de lançamento de um filme não pode ser anterior a 1900.
- O resumo de um filme deve ter no máximo 500 caracteres.
- A avaliação de um filme deve estar entre 0 e 5 estrelas.
- A exclusão de gêneros, atores ou filmes relacionados é protegida para preservar a integridade dos dados.

## Qualidade de código

Para executar o Flake8:

```bash
flake8
```

## Observações

Este projeto foi desenvolvido para fins de estudo e portfólio.
