# Manager.Frotas 🚚

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Tested-2EAD33?logo=playwright&logoColor=white)

**Manager.Frotas** é um ecossistema SaaS B2B corporativo para gestão de frotas, controle de compras, estoque e manutenção de veículos, construído com foco em escalabilidade, clean code e segurança de dados.

## 🧪 Ambiente de Demonstração
Acesse a aplicação em produção pela URL unificada (Cloudflare Workers com failover automático): **[https://manager-frotas.rfpanfil.workers.dev](https://manager-frotas.rfpanfil.workers.dev)**

🔐 **Credenciais de Acesso (Mock):**
- **E-mail:** `admin@demo.com`
- **Senha:** `Demo@admin`
- **Acesso Rápido:** Você também pode utilizar o atalho **"Preencher com Usuário Demo"** direto na tela de Login.
> *Nota: O banco de dados relacional sofre wipes (reset) programados para manter a integridade do portfólio.*

## 🛠️ Stack Tecnológico

**Frontend**
- **Framework:** React 19 + Vite
- **Gestão de Estado & Fetching:** React Context e React Query (Caching e Stale-while-revalidate)
- **Estilização & UI:** Componentização moderna e responsiva focada em Dashboards B2B
- **Entrega:** Cloudflare Workers (Edge Proxy unificado) com **Orange Pi RV (24/7)** como servidor primário e **Vercel** como backup automático (failover)

**Backend**
- **Framework:** Python + FastAPI (Alta performance e assíncrono)
- **Banco de Dados:** PostgreSQL Serverless (Hospedado na Neon.tech)
- **Armazenamento de Arquivos:** Cloudinary em modo privado (entrega autenticada pelo backend)
- **ORM & Conexão:** SQLAlchemy + Alembic
- **Segurança:** Autenticação JWT (`PyJWT`), hashing `bcrypt`, proteção de origem na borda e mitigação severa de IDOR

**DevOps & Automação de Qualidade (QA)**
- **Testes E2E:** Playwright (Suíte completa cobrindo fluxos de CRUD e RBAC)
- **Infraestrutura & Alta Disponibilidade:** **Cloudflare Workers** na borda roteando **1º Orange Pi RV (Servidor Primário 24/7)** → **2º Render (API) + Vercel (Frontend)** como backup automático (failover) em caso de indisponibilidade
- **Conteinerização:** Docker Ready

## 🏗 Arquitetura e Engenharia (Layered Architecture)
> 🔒 **Nota de Privacidade:** O código-fonte do Backend (API em FastAPI) e a infraestrutura de banco de dados encontram-se em um repositório **privado** por diretrizes de segurança e proteção de propriedade intelectual. Toda a arquitetura e governança descritas neste documento referem-se ao motor que opera ativamente em produção na nuvem para alimentar esta interface.

O sistema adota uma separação rígida de responsabilidades:
- **Frontend (SPA):** React com Zustand (State Management) e React Query para cache de dados e stale-while-revalidate. Interface componentizada e responsiva.
- **Backend (API):** FastAPI orientado a serviços. As rotas (Controllers) são anêmicas e atuam apenas como portas HTTP, injetando dependências e delegando a orquestração pesada para a camada de *Services*.

## 🛡️ Segurança e Governança (Zero Trust)
A infraestrutura foi desenhada para resistir a ataques comuns (OWASP):
- **Zero Trust:** A interface React é tratada apenas como uma camada de apresentação. Absolutamente todas as validações de papéis (RBAC) ocorrem no backend via dependências (`Depends(get_current_user)`).
- **Isolamento de Tenant (SaaS):** Prevenção severa contra IDOR (Insecure Direct Object Reference). As queries do SQLAlchemy obrigatoriamente filtram os dados pela `empresa_id` vinculada ao token JWT do usuário, garantindo que os dados de uma frota jamais vazem para outra.
- **Gestão de Segredos:** Remoção estrita de arquivos `.env` do controle de versão. Credenciais, strings do PostgreSQL (Neon.tech) e JWT Secrets são injetados puramente via ambiente.

## 🏆 Desafios Técnicos Vencidos
1. **Automação E2E com Busca Cega:** Para garantir regressão zero, a suíte do Playwright foi programada para ignorar classes CSS (que são voláteis) e utilizar *Role-Based Locators* (ex: buscar pelo papel de botão ou texto), simulando exatamente a acessibilidade de um usuário humano na esteira de CI/CD.
2. **Concorrência de Estoque:** Lidar com a lógica de baixa de peças em tempo real exigiu transações atômicas no PostgreSQL para evitar *race conditions* quando múltiplos mecânicos requisitam a mesma peça simultaneamente.

## 🎯 Módulos Principais
- **Dashboards:** KPIs financeiros e operacionais.
- **Compras & Estoque:** Cotações dinâmicas, Ordens de Compra, controle de peças em litros/unidades e serialização (chassi/pneus).
- **Roteirização:** Acompanhamento telemétrico em mapa.

## ⚙️ Como Executar Localmente

**Pré-requisitos:**
- Node.js v18+
- Python 3.11+
- Instância PostgreSQL (Local ou Cloud)

**1. Inicializando a API (Backend):**
```bash
cd backend
python -m venv venv
# Ative o ambiente virtual (Windows: venv\Scriptsctivate | Mac/Linux: source venv/bin/activate)
pip install -r requirements.txt
# Crie um arquivo .env baseado nas variáveis necessárias (DATABASE_URL, SECRET_KEY, etc)
uvicorn main:app --reload
```

**2. Inicializando a Aplicação (Frontend):**
```bash
cd frontend
npm install
# Configure o .env local apontando para o backend (ex: VITE_API_URL=http://localhost:8000)
npm run dev
```

---
*Projeto proprietário - Portfólio de Engenharia de Software.*
