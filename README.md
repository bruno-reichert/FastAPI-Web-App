**Nota:** Este projeto foi desenvolvido seguindo o curso completo de FastAPI de [Corey Schafer](https://github.com/CoreyMSchafer/FastAPI-19-Deployment-Docker-GCR), incluindo a etapa de deploy com Docker (originalmente para Google Cloud Run, posteriormente migrado — ver "Infraestrutura" abaixo).

_Sobre o projeto_

Aplicação web full-stack de blog, construída inteiramente com FastAPI — diferente de projetos como o Bookly (API pura, sem interface) ou o app de filmes em React (frontend separado consumindo uma API externa), aqui tanto a lógica de back-end quanto a interface (renderizada no servidor via Jinja templates) são servidas pela mesma aplicação Python.

**Demo:** [fastapi-web-app-3xta.onrender.com](https://fastapi-web-app-3xta.onrender.com/)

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
