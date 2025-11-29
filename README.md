# API Bancária — FastAPI + JWT

Projeto simples de uma API assíncrona para operações bancárias (depósitos, saques e extrato), utilizando **FastAPI**, **JWT** e relacionamento entre contas e transações.

## Funcionalidades

- Criar contas bancárias
- Registrar depósitos e saques
- Listar transações (extrato)
- Autenticação com JWT para proteger rotas

## Tecnologias

- Python / FastAPI
- PostgreSQL + SQLAlchemy / Databases (async)
- JWT (python-jose)

## Como executar

```bash
poetry install
poetry shell
uvicorn src.main:app --reload
```
## Acesse em:

📄 Swagger → http://localhost:8000/docs  
📄 Redoc → http://localhost:8000/redoc  

## Autenticação

1) Gerar token:

    POST /auth/login
    {
      "user_id": 1
    }

2) Usar o token nas rotas protegidas:

    Authorization: Bearer <seu_token>

## Endpoints

### Auth
| Método | Rota         | Descrição |
|--------|--------------|-----------|
| POST   | /auth/login  | Gera JWT  |

### Accounts
| Método | Rota        | Descrição     |
|--------|-------------|---------------|
| POST   | /accounts   | Cria conta    |
| GET    | /accounts   | Lista contas  |

### Transactions
| Método | Rota                         | Descrição          |
|--------|------------------------------|--------------------|
| POST   | /transactions                | Depósito/Saque     |
| GET    | /accounts/{id}/transactions  | Extrato da conta   |

---

Projeto desenvolvido como desafio prático — FastAPI + JWT + Banco Assíncrono no curso Luizalabs - Back-end com Python da Digital Innovation One.
