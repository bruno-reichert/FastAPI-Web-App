**Nota:** Este projeto foi desenvolvido seguindo o curso completo de FastAPI de [Corey Schafer](https://github.com/CoreyMSchafer/FastAPI-19-Deployment-Docker-GCR), incluindo a etapa de deploy com Docker (originalmente para Google Cloud Run, posteriormente migrado — ver "Infraestrutura" abaixo).

_Sobre o projeto_

Aplicação web full-stack de blog, construída inteiramente com FastAPI — diferente de projetos como o Bookly (API pura, sem interface) ou o app de filmes em React (frontend separado consumindo uma API externa), aqui tanto a lógica de back-end quanto a interface (renderizada no servidor via Jinja templates) são servidas pela mesma aplicação Python.

**Demo:** [fastapi-web-app-3xta.onrender.com](https://fastapi-web-app-3xta.onrender.com/)

Conta de teste para explorar endpoints autenticados sem passar pelo fluxo de verificação por e-mail (que usa uma caixa de testes/sandbox): `email: webappdemo@mail.com` / `senha: webappdemo`

_Infraestrutura_

O projeto foi originalmente implantado no Google Cloud Run, seguindo o tutorial. Migrei o deploy para o Render para evitar a necessidade de manter uma conta de faturamento do Google Cloud ativa — mesmo dentro da camada gratuita (Always Free), o Cloud Run exige uma forma de pagamento vinculada ao projeto, o que mantém um risco residual de cobranças inesperadas. Como o banco de dados (Neon), o armazenamento de imagens (Amazon S3), e o serviço de e-mail já eram serviços externos independentes do Google Cloud, a migração exigiu apenas mover o container em si — sem nenhuma mudança de banco de dados ou perda de dados.

_Funcionalidades_
- Autenticação de usuários (cadastro, login, e recuperação de senha por e-mail)
- Criação, edição e exclusão de posts (CRUD), com sistema de curtidas
- Upload de foto de perfil, com armazenamento em Amazon S3
- Persistência em banco de dados PostgreSQL (hospedado via Neon), com migrações via Alembic
- Testes automatizados (pytest)
- Cabeçalhos de segurança HTTP configurados via middleware
- Containerização com Docker (multi-stage build, usuário non-root)
- Deploy em produção via Render

_Tecnologias_
- Python, FastAPI, SQLAlchemy (async)
- Jinja2 (templates)
- PostgreSQL (via Neon), Alembic (migrações)
- Amazon S3 (armazenamento de imagens)
- Pytest (testes automatizados)
- Docker, Render
- Gerenciamento de dependências via `uv`

_Como rodar localmente_
```bash
git clone [seu repositório]
cd fastapi_blog
uv sync
```
Configure seu arquivo `.env` com as variáveis necessárias (banco de dados, S3, e-mail, chave secreta, URL do frontend):
```env
DATABASE_URL=postgresql+psycopg://user:password@host/dbname
SECRET_KEY=sua_chave_secreta
S3_BUCKET_NAME=seu_bucket
S3_ACCESS_KEY_ID=sua_chave
S3_SECRET_ACCESS_KEY=sua_chave_secreta_s3
MAIL_SERVER=smtp.exemplo.com
MAIL_USERNAME=seu_email
MAIL_PASSWORD=sua_senha
FRONTEND_URL=http://localhost:8000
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

---

**Note:** This project was built following Corey Schafer's complete FastAPI course (https://github.com/CoreyMSchafer/FastAPI-19-Deployment-Docker-GCR), including the deployment step with Docker (originally to Google Cloud Run, later migrated — see "Infrastructure" below).

_About the project_

A full-stack blog web application, built entirely with FastAPI — unlike projects such as Bookly (a pure API, no interface) or the React movie app (a separate front-end consuming an external API), here both the back-end logic and the interface (server-rendered via Jinja templates) are served by the same Python application.

**Demo:** [fastapi-web-app-3xta.onrender.com](https://fastapi-web-app-3xta.onrender.com/)

Demo account for exploring authenticated endpoints without going through the email verification flow (which uses a sandbox inbox): `email: webappdemo@mail.com` / `password: webappdemo`

_Infrastructure_

The project was originally deployed to Google Cloud Run, following the tutorial. I migrated the deployment to Render to avoid needing to keep an active Google Cloud billing account — even within the Always Free tier, Cloud Run requires a payment method linked to the project, which keeps a residual risk of unexpected charges. Since the database (Neon), image storage (Amazon S3), and the email service were already external services independent of Google Cloud, the migration only required moving the container itself — with no database changes or data loss.

_Features_
- User authentication (signup, login, and email password recovery)
- Creating, editing, and deleting posts (CRUD), with a likes system
- Profile picture uploads, stored on Amazon S3
- PostgreSQL database persistence (hosted via Neon), with Alembic migrations
- Automated tests (pytest)
- HTTP security headers configured via middleware
- Containerization with Docker (multi-stage build, non-root user)
- Production deployment via Render

_Technologies_
- Python, FastAPI, SQLAlchemy (async)
- Jinja2 (templates)
- PostgreSQL (via Neon), Alembic (migrations)
- Amazon S3 (image storage)
- Pytest (automated tests)
- Docker, Render
- Dependency management via `uv`

_Running locally_
```bash
git clone [your repository]
cd fastapi_blog
uv sync
```
Set up your `.env` file with the required variables (database, S3, email, secret key, frontend URL):
```env
DATABASE_URL=postgresql+psycopg://user:password@host/dbname
SECRET_KEY=your_secret_key
S3_BUCKET_NAME=your_bucket
S3_ACCESS_KEY_ID=your_key
S3_SECRET_ACCESS_KEY=your_s3_secret_key
MAIL_SERVER=smtp.example.com
MAIL_USERNAME=your_email
MAIL_PASSWORD=your_password
FRONTEND_URL=http://localhost:8000
```
```bash
uv run alembic upgrade head
uv run fastapi dev main.py
```

_Running tests_
```bash
uv run pytest
```

_Running with Docker_
```bash
docker build -t fastapi-web-app .
docker run -p 8080:8080 fastapi-web-app
```
