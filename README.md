# FastAPI Web App

**Nota:** Este projeto foi desenvolvido seguindo o curso completo de FastAPI de [Corey Schafer](https://github.com/CoreyMSchafer/FastAPI-19-Deployment-Docker-GCR), incluindo a etapa de deploy com Docker e Google Cloud Run.

_Sobre o projeto_

Aplicação web full-stack de blog, construída inteiramente com FastAPI — diferente de projetos como o Bookly (API pura, sem interface) ou o app de filmes em React (frontend separado consumindo uma API externa), aqui tanto a lógica de back-end quanto a interface (renderizada no servidor via Jinja templates) são servidas pela mesma aplicação Python.

**Demo:** [fastapi-service-605488623154.us-east4.run.app](https://fastapi-service-605488623154.us-east4.run.app/)

_Funcionalidades_

- Autenticação de usuários (cadastro e login)
- Criação, edição e exclusão de posts (CRUD)
- Persistência em banco de dados PostgreSQL (hospedado via Neon)
- Interface renderizada no servidor (Jinja templates)
- Containerização com Docker
- Deploy em produção via Google Cloud Run

_Tecnologias_

- Python, FastAPI
- Jinja2 (templates)
- PostgreSQL (via Neon) com psycopg
- Docker
- Google Cloud Run

_Como rodar localmente_

```bash
git clone [seu repositório]
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Configure sua variável de ambiente com a string de conexão do seu banco PostgreSQL (Neon ou local):

```env
DATABASE_URL=postgresql+psycopg://user:password@host/dbname
```

```bash
uvicorn app.main:app --reload
```

## Como rodar com Docker

```bash
docker build -t fastapi-web-app .
docker run -p 8080:8080 fastapi-web-app
```
