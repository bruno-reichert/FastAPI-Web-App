**Nota:** Este projeto foi desenvolvido seguindo o curso completo de FastAPI de [Corey Schafer](https://github.com/CoreyMSchafer/FastAPI-19-Deployment-Docker-GCR), incluindo a etapa de deploy com Docker e Google Cloud Run.

_Sobre o projeto_

Aplicação web full-stack de blog, construída inteiramente com FastAPI — diferente de projetos como o Bookly (API pura, sem interface) ou o app de filmes em React (frontend separado consumindo uma API externa), aqui tanto a lógica de back-end quanto a interface (renderizada no servidor via Jinja templates) são servidas pela mesma aplicação Python.

**Demo:** [fastapi-service-605488623154.us-east4.run.app](https://fastapi-service-605488623154.us-east4.run.app/)

_Funcionalidades_

- Autenticação de usuários (cadastro, login, e recuperação de senha por e-mail)
- Criação, edição e exclusão de posts (CRUD), com sistema de curtidas
- Upload de foto de perfil, com armazenamento em Amazon S3
- Persistência em banco de dados PostgreSQL (hospedado via Neon), com migrações via Alembic
- Testes automatizados (pytest)
- Cabeçalhos de segurança HTTP configurados via middleware
- Containerização com Docker (multi-stage build, usuário non-root)
- Deploy em produção via Google Cloud Run

_Tecnologias_

- Python, FastAPI, SQLAlchemy (async)
- Jinja2 (templates)
- PostgreSQL (via Neon), Alembic (migrações)
- Amazon S3 (armazenamento de imagens)
- Pytest (testes automatizados)
- Docker, Google Cloud Run
- Gerenciamento de dependências via `uv`

_Como rodar localmente_

```bash
git clone [seu repositório]
cd fastapi_blog
uv sync
```

Configure seu arquivo `.env` com as variáveis necessárias (banco de dados, S3, e-mail, chave secreta):

```env
DATABASE_URL=postgresql+psycopg://user:password@host/dbname
SECRET_KEY=sua_chave_secreta
S3_BUCKET_NAME=seu_bucket
S3_ACCESS_KEY_ID=sua_chave
S3_SECRET_ACCESS_KEY=sua_chave_secreta_s3
MAIL_SERVER=smtp.exemplo.com
MAIL_USERNAME=seu_email
MAIL_PASSWORD=sua_senha
```

```bash
uv run alembic upgrade head
uv run fastapi dev main.py
```

_Como rodar os testes_

```bash
uv run pytest
```

_Como rodar com Docker_

```bash
docker build -t fastapi-web-app .
docker run -p 8080:8080 fastapi-web-app
```
