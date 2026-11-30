# Controle de Gastos Pessoais

Aplicação web Full Stack para gestão de finanças pessoais, desenvolvida com **Python (Flask)** no backend, **MySQL 8.0** para persistência relacional e **HTML5, CSS3 e JavaScript** no frontend, totalmente conteinerizada com **Docker** e **Docker Compose**.

## Funcionalidades

* **Autenticação e Usuários:** Cadastro de usuários e login com controle de sessão.
* **Gestão de Despesas:** Registro, categorização e acompanhamento de gastos diários.
* **Cartão de Crédito e Parcelamentos:** Controle de compras no cartão, acompanhamento de parcelas ativas e integração automática com o fluxo de despesas.
* **Despesas Recorrentes:** Cadastro e gestão de contas fixas e lançamentos periódicos.
* **Orçamentos Mensais:** Definição de limites de gastos por categoria e monitoramento de consumo.
* **Metas Financeiras:** Criação de objetivos financeiros com histórico de evolução e aportes.
* **Relatórios:** Visualização consolidada dos gastos e indicadores financeiros.

## Arquitetura e Tecnologias

* **Backend:** Python 3.10, Flask (Factory Pattern + Blueprints), Gunicorn
* **ORM e Migrações:** Flask-SQLAlchemy, Flask-Migrate (Alembic), PyMySQL
* **Banco de Dados:** MySQL 8.0
* **Frontend:** HTML5 (Jinja2 Templates), CSS3 e JavaScript (Vanilla JS)
* **Infraestrutura:** Docker e Docker Compose (com healthcheck e execução automática de migrações)

## Estrutura do Projeto

```text
controle-gastos-pessoais/
├── migrations/          # Histórico de migrações do banco (Flask-Migrate / Alembic)
├── models/              # Modelos relacionais SQLAlchemy (Usuário, Despesa, Cartão, Meta, Orçamento, Recorrência)
├── routes/              # Blueprints REST/Web separados por domínio
├── static/
│   ├── img/             # Recursos visuais
│   ├── js/              # Scripts de integração e regras de interface
│   └── *.css            # Folhas de estilo por módulo
├── templates/           # Páginas HTML renderizadas pelo Flask
├── app.py               # Application Factory e registro de Blueprints
├── config.py            # Configurações da aplicação e conexão com o banco
├── db.py                # Instância do SQLAlchemy
├── Dockerfile           # Imagem da aplicação Python + Gunicorn
├── docker-compose.yml   # Orquestração dos serviços (API + MySQL 8.0)
└── requirements.txt     # Dependências Python
```

## Minha Contribuição no Projeto

Projeto desenvolvido em equipe durante a graduação em TI, com atuação focada no **Backend, modelagem de dados e conteinerização**:
* Estruturação da aplicação em **Flask** utilizando *Application Factory* e modularização por **Blueprints** (`routes/`).
* Modelagem relacional com **SQLAlchemy** (`models/`) e versionamento de schema com **Flask-Migrate**.
* Configuração do ambiente **Docker** e **Docker Compose**, incluindo sincronização de inicialização com o **MySQL 8.0** e aplicação automática de migrações (`flask db upgrade`) antes da subida do servidor **Gunicorn**.

## Como Executar o Projeto

### Pré-requisitos
* [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/) instalados.

### Passo a passo com Docker (Recomendado)

```bash
# 1. Clone o repositório
git clone [https://github.com/caiomatheus-dev/controle-gastos-pessoais.git](https://github.com/caiomatheus-dev/controle-gastos-pessoais.git)

# 2. Acesse a pasta do projeto
cd controle-gastos-pessoais

# 3. Suba os containers da aplicação e do banco MySQL
docker-compose up --build
```

O `docker-compose` aguarda automaticamente o MySQL ficar saudável (*healthcheck*), aplica as migrações pendentes (`flask db upgrade`) e inicia o servidor **Gunicorn** na porta `5000`.

* **Aplicação Web:** `http://localhost:5000`
* **MySQL (porta externa mapeada):** `localhost:3307`
