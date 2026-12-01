# MAFE — Maturidade Feliz (Site Público e API)

Site público oficial do grupo social **MAFE — Maturidade Feliz**, projeto de voleibol adaptado voltado para a terceira idade em Mairiporã-SP (em parceria com o programa Escola da Família).

Este repositório reúne em uma única base de código o **Front-end em ReactJS (Vite)** e o **Back-end (API REST em Node.js + Express + MySQL/TiDB)** responsáveis por exibir publicamente as fotos, vídeos, categorias, apoiadores e estatísticas do grupo.

> **Site no ar (Produção):** A aplicação publicada pode ser acessada diretamente em **[https://maturidadefeliz.onrender.com](https://maturidadefeliz.onrender.com)** (sem precisar instalar localmente para testar ou navegar).

---

## Sumário

- [Visão Geral e Funcionamento](#visão-geral-e-funcionamento)
- [Arquitetura e Estrutura de Pastas](#arquitetura-e-estrutura-de-pastas)
- [Bibliotecas Utilizadas](#bibliotecas-utilizadas)
  - [Front-end (ReactJS)](#front-end-reactjs)
  - [Back-end (API Node.js / Express)](#back-end-api-nodejs--express)
  - [Ferramentas de Build, Tipagem e Testes](#ferramentas-de-build-tipagem-e-testes)
- [Banco de Dados](#banco-de-dados)
- [Como Instalar e Executar em Outra Máquina](#como-instalar-e-executar-em-outra-máquina)
  - [1. Pré-requisitos](#1-pré-requisitos)
  - [2. Clonar o repositório e instalar dependências](#2-clonar-o-repositório-e-instalar-dependências)
  - [3. Configurar o Banco de Dados](#3-configurar-o-banco-de-dados)
  - [4. Configurar Variáveis de Ambiente](#4-configurar-variáveis-de-ambiente)
  - [5. Executar a Aplicação](#5-executar-a-aplicação)
- [Como Utilizar a API](#como-utilizar-a-api)
  - [Endpoints Disponíveis](#endpoints-disponíveis)
  - [Exemplos de Chamadas e Respostas](#exemplos-de-chamadas-e-respostas)
  - [Códigos de Resposta HTTP e CORS](#códigos-de-resposta-http-e-cors)
- [Testes e Verificações](#testes-e-verificações)

---

## Visão Geral e Funcionamento

O sistema do MAFE é dividido em duas aplicações que compartilham o mesmo banco de dados relacional (`mafe_db`):

1. **Painel Administrativo** *(repositório separado)*: realiza o cadastro, edição e desativação de mídias, categorias, apoiadores e estatísticas.
2. **Site Público (este repositório)**: disponibiliza uma aplicação web acessível ao público geral que consulta os registros ativos no banco de dados e contabiliza visualizações.

### Fluxo de funcionamento

1. O servidor (`server.ts`) inicia a API Express (`server/app.js`) e, no mesmo processo HTTP, entrega o front-end React (via middleware do Vite em desenvolvimento ou arquivos estáticos de `dist/` em produção).
2. As páginas React consomem a API por meio de `fetch` (`src/services/api.js`) e hooks customizados (`src/hooks/useSiteContent.js`).
3. A API conecta-se ao MySQL/TiDB via pool de conexões `mysql2/promise` (`server/db.js`), valida parâmetros (`server/validation.js`) e retorna apenas registros com `ativo = TRUE`.
4. Ao abrir uma foto, vídeo ou card de apoiador nos modais da Galeria ou de Apoiadores, o front-end envia uma requisição `PATCH` para incrementar o contador de visualizações diretamente no banco.

### Páginas e Funcionalidades do Front-end

- **Início (`/`):** carrossel com as 5 mídias mais recentes (*Momentos que Ficam*), carrossel de apoiadores ativos e links diretos de contato (WhatsApp, Facebook e E-mail).
- **Quem Somos (`/quem-somos`):** apresentação institucional do projeto, modal informativo para participação via WhatsApp e indicadores dinâmicos (ano de fundação, anos de atuação calculados automaticamente, quantidade de participantes e torneios).
- **Galeria (`/galeria`):** listagem completa de fotos e vídeos ordenados por visualizações e data, com busca por título, filtros por categoria, tipo (`Fotos`, `Vídeos`, `Ambos`) e ano, suporte a *deep-link* (`?midia=<id>`), reprodução em modal (YouTube embed, vídeo MP4/WebM/OGG ou imagem) e contador de visualizações.
- **Apoiadores (`/apoiadores`):** listagem de empresas parceiras com logo, descrição, visualizações, *deep-link* (`?apoiador=<id>`), modal com link externo sanitizado (`http`/`https`) e botão de contato com a coordenação.
- **Acessibilidade e Responsividade:** cabeçalho com alternância persistente (`localStorage`) entre Modo Claro, Modo Escuro e Alto Contraste, *skip link* (`Pular para o conteúdo`), atributos WAI-ARIA e layout adaptável para celular, tablet e desktop.

---

## Arquitetura e Estrutura de Pastas

```text
siteMAFE-v2/
├── server.ts                  # Ponto de entrada do servidor HTTP (API + Vite/SPA)
├── server/                    # Camada de back-end da API
│   ├── app.js                 # Instância Express, CORS, rotas /api/* e tratamento de erros
│   ├── db.js                  # Pool mysql2 e consultas SQL parametrizadas
│   ├── db-config.js           # Parser de DATABASE_URL, configuração TLS e regras de CORS
│   └── validation.js          # Validação de IDs, filtros da galeria e cálculo de anos ativos
├── src/                       # Front-end ReactJS (SPA)
│   ├── main.jsx               # Montagem do React no elemento #root
│   ├── App.jsx                # Definição de rotas (BrowserRouter) e moldura global
│   ├── index.css              # Tokens de tema (claro, escuro, alto contraste) e estilos base
│   ├── assets/                # Imagens estáticas locais (logo e fotos da equipe)
│   ├── components/            # SiteFrame (header/footer), PageBanner e UI (Button, Dialog, Select)
│   ├── hooks/                 # Hooks assíncronos de consumo de dados (useSiteContent.js)
│   ├── lib/                   # Utilitários de YouTube/URL/filtros (media-utils.js) e textos fixos
│   ├── pages/                 # Páginas Inicio, QuemSomos, Galeria, Apoiadores e PaginaErro (404)
│   └── services/              # Cliente HTTP fetch, timeout, AbortController e normalizadores (api.js)
├── tests/                     # Suíte de testes automatizados (node:test)
│   ├── logic.test.js          # Testes unitários de utilitários e normalizadores do front-end
│   └── server.test.js         # Testes de configuração, validação SQL, CORS e rotas da API
├── public/                    # Arquivos públicos estáticos (_redirects, favicon.png, robots.txt)
│   └── assets/aistudio/
│       └── schema_fb4916a6.sql # Script SQL de referência para criação das tabelas no MySQL/TiDB
├── .env.example               # Modelo das variáveis de ambiente necessárias
├── package.json               # Dependências e scripts npm
├── tsconfig.json              # Configuração TypeScript e alias @/ -> src/
└── vite.config.ts             # Configuração do bundler Vite
```

---

## Bibliotecas Utilizadas

Todas as dependências estão declaradas no arquivo `package.json`:

### Front-end (ReactJS)

| Biblioteca | Versão | Finalidade na aplicação |
| :--- | :--- | :--- |
| `react` | `^19.0.1` | Construção da interface declarativa com componentes funcionais e hooks |
| `react-dom` | `^19.0.1` | Renderização da aplicação React no DOM do navegador |
| `react-router-dom` | `^7.18.5` | Roteamento SPA (`/`, `/quem-somos`, `/galeria`, `/apoiadores`, `*`) e leitura de query params |
| `vite` | `^8.3.0` | Servidor de desenvolvimento rápido e empacotamento para produção (`dist/`) |
| `@vitejs/plugin-react` | `^6.1.1` | Integração oficial do React JSX com o Vite |
| `embla-carousel-react` | `^8.6.0` | Carrosséis interativos de momentos recentes e apoiadores na página inicial |
| `lucide-react` | `^0.546.0` | Biblioteca de ícones SVG acessíveis utilizados em toda a interface |
| `@radix-ui/react-slot` | `^1.5.0` | Composição polimórfica (`asChild`) no componente `Button` |
| `@radix-ui/react-dialog` | `^1.3.1` | Declarada no `package.json` (os modais atuais utilizam implementação própria em `Dialog.jsx` com Context API) |
| `@radix-ui/react-select` | `^2.4.1` | Declarada no `package.json` (os seletores atuais utilizam implementação própria em `Select.jsx` com Context API) |
| `motion` | `^12.23.24` | Declarada no `package.json` (disponível para animações; a interface atual utiliza CSS Modules) |
| `tailwindcss` / `@tailwindcss/vite` | `^4.3.3` | Declaradas no `package.json` (o visual ativo utiliza `src/index.css` com CSS Modules `*.module.css`) |

### Back-end (API Node.js / Express)

| Biblioteca | Versão | Finalidade na aplicação |
| :--- | :--- | :--- |
| `express` | `^4.21.2` | Criação do servidor HTTP, roteamento `/api/*`, middlewares e entrega da SPA |
| `mysql2` | `^3.24.6` | Driver assíncrono (`mysql2/promise`) com pool de conexões TLS e *prepared statements* para MySQL/TiDB |
| `cors` | `^2.8.6` | Controle dinâmico de origens permitidas (`FRONTEND_URL`) e métodos HTTP aceitos |
| `dotenv` | `^17.2.3` | Carregamento das variáveis de ambiente dos arquivos `.env` e `.env.local` |
| `tsx` | `^4.21.0` | Execução direta do servidor `server.ts` em desenvolvimento e execução da suíte de testes |

### Ferramentas de Build, Tipagem e Testes

| Biblioteca / Módulo | Versão | Finalidade |
| :--- | :--- | :--- |
| `typescript` | `^7.0.2` | Verificação estática de sintaxe/tipos via `npm run lint` (`tsc --noEmit`) |
| `esbuild` | `^0.28.0` | Transpilação/empacotamento interno do Vite |
| `autoprefixer` | `^10.4.21` | Suporte a prefixos CSS |
| `@types/node`, `@types/express`, `@types/cors`, `@types/react`, `@types/react-dom` | — | Definições de tipos para o ambiente TypeScript/Node/React |
| `node:test` e `node:assert/strict` | Nativo (Node 22+) | Execução dos 13 testes automatizados em `tests/` |

---

## Banco de Dados

O sistema utiliza um banco **MySQL 8.0+ / MariaDB / TiDB** chamado `mafe_db`, com 4 tabelas definidas em `public/assets/aistudio/schema_fb4916a6.sql`:

1. **`categorias_galeria`**: categorias usadas nos filtros da galeria (`id`, `nome`).
2. **`midias`**: fotos e vídeos exibidos na Home e na Galeria (`id`, `categoria_id` com `FOREIGN KEY` para `categorias_galeria.id`, `titulo`, `descricao`, `url_midia`, `tipo_midia` `ENUM('foto','video')`, `ano`, `visualizacoes`, `ativo`, `criado_em`).
3. **`apoiadores`**: empresas e parceiros exibidos na Home e em Apoiadores (`id`, `nome_empresa`, `descricao`, `logo_url`, `site_url`, `visualizacoes`, `ativo`).
4. **`estatisticas_grupo`**: métricas institucionais exibidas em Quem Somos (`id`, `quantidade_participantes`, `quantidade_torneios`, `ano_fundacao`).

---

## Como Instalar e Executar em Outra Máquina

### 1. Pré-requisitos

- **Node.js** versão `20+` (recomendado `22.x`, igual ao ambiente de produção).
- **npm** (instalado junto com o Node.js).
- **Git** para clonar o repositório.
- Acesso a um servidor **MySQL 8+**, **MariaDB** ou cluster **TiDB Cloud** com o banco `mafe_db` criado.

### 2. Clonar o repositório e instalar dependências

```bash
git clone https://github.com/nycpacheco/siteMAFE-v2.git
cd siteMAFE-v2
npm install
```

### 3. Configurar o Banco de Dados

Caso o banco externo ainda não possua as tabelas criadas, execute o script `public/assets/aistudio/schema_fb4916a6.sql` no seu MySQL/TiDB (via cliente MySQL, Workbench, DBeaver ou console do provedor):

```bash
mysql -h SEU_HOST -P 4000 -u SEU_USUARIO -p < public/assets/aistudio/schema_fb4916a6.sql
```

*(Esse script cria o banco `mafe_db`, as 4 tabelas e dados iniciais de categorias e estatísticas.)*

### 4. Configurar Variáveis de Ambiente

Copie o arquivo `.env.example` para `.env`:

```bash
# Linux / macOS
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Edite o `.env` com os dados da máquina/banco (nunca suba o `.env` para o GitHub):

```env
# String de conexão do MySQL ou TiDB (obrigatória para a API funcionar)
DATABASE_URL=mysql://USUARIO:SENHA@HOST:4000/mafe_db

# Para MySQL local sem SSL, adicione ?ssl=false ao final da URL:
# DATABASE_URL=mysql://root:sua_senha@127.0.0.1:3306/mafe_db?ssl=false

# Origem(ns) do front-end autorizada(s) no CORS em produção (separadas por vírgula se houver mais de uma)
FRONTEND_URL=

# Porta do servidor HTTP (padrão: 3000)
PORT=3000

# URL base da API consumida pelo front-end React.
# Deixe vazio ("") quando front-end e back-end rodarem no mesmo servidor/domínio.
# Se hospedar separados, informe a URL da API (ex.: https://sua-api.onrender.com).
VITE_API_URL=
```

> **Observações importantes:**
> - Se o `NODE_ENV=production` estiver ativo e `FRONTEND_URL` estiver vazio, requisições cross-origin serão bloqueadas com HTTP `403`.
> - Em ambiente local com `ssl=false`, a conexão não exige TLS; em nuvem (ex.: TiDB Cloud), o servidor habilita `TLSv1.2` automaticamente. Caso use certificado autoassinado, é possível definir `DB_SSL_REJECT_UNAUTHORIZED=false`.

### 5. Executar a Aplicação

#### Modo Desenvolvimento (Front-end + Back-end juntos com Vite)

```bash
npm run dev
```

Acesse no navegador: `http://localhost:3000`.

O comando `npm run dev` executa `tsx server.ts`, iniciando simultaneamente a API (`/api/*`) e o servidor de desenvolvimento do React com Vite na mesma porta.

#### Modo Produção (Build do React + Servidor Express)

1. Gere os arquivos estáticos otimizados do React em `dist/`:
   ```bash
   npm run build
   ```
2. Inicie o servidor em modo produção:
   ```bash
   # Linux / macOS
   NODE_ENV=production npm start

   # Windows (PowerShell)
   $env:NODE_ENV="production"; npm start
   ```
3. Acesse `http://localhost:3000` (a API servirá os endpoints `/api/*` e entregará a pasta `dist/`).

---

## Como Utilizar a API

A API pública foi projetada para consulta dos dados exibidos ao público e registro de visualizações. Todas as consultas de listagem filtram automaticamente apenas registros ativos (`ativo = TRUE`).

### Endpoints Disponíveis

| Método | Rota | Parâmetros | Descrição | Tabelas consultadas |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/status` | — | Verifica se a API está ativa e se `DATABASE_URL` está configurada | — |
| `GET` | `/api/public/midias` | Query opcionais: `categoria_id`, `tipo_midia` (`foto`/`video`), `ano` (`1900`–`2200`), `busca` | Lista mídias ativas com nome da categoria, ordenadas por visualizações e data | `midias`, `categorias_galeria` |
| `GET` | `/api/public/midias/recentes` | — | Retorna até 5 mídias ativas mais recentes para a Home | `midias`, `categorias_galeria` |
| `GET` | `/api/public/categorias` | — | Lista todas as categorias da galeria em ordem alfabética | `categorias_galeria` |
| `GET` | `/api/public/apoiadores` | — | Lista apoiadores ativos ordenados por ID | `apoiadores` |
| `GET` | `/api/public/estatisticas` | — | Retorna estatísticas do grupo e calcula `anos_de_atuacao` | `estatisticas_grupo` |
| `PATCH` | `/api/public/midias/:id/visualizacao` | Path: `:id` (inteiro positivo) | Soma `+1` em `visualizacoes` de uma mídia ativa | `midias` |
| `PATCH` | `/api/public/apoiadores/:id/visualizacao` | Path: `:id` (inteiro positivo) | Soma `+1` em `visualizacoes` de um apoiador ativo | `apoiadores` |

### Exemplos de Chamadas e Respostas

#### 1. Verificar status da API
```bash
curl http://localhost:3000/api/status
```
Resposta (`200 OK`):
```json
{
  "status": "ok",
  "service": "mafe-public-api",
  "databaseConfigured": true,
  "timestamp": "2026-12-01T12:00:00.000Z"
}
```

#### 2. Listar mídias da galeria (com filtros opcionais)
```bash
curl "http://localhost:3000/api/public/midias?tipo_midia=video&ano=2026&busca=torneio"
```
Resposta (`200 OK`):
```json
{
  "midias": [
    {
      "id": 1,
      "categoria_id": 1,
      "categoria_nome": "Competições e Torneios",
      "titulo": "Torneio Regional 2026",
      "descricao": "Melhores momentos da equipe.",
      "url_midia": "https://www.youtube.com/watch?v=VIDEO_ID",
      "tipo_midia": "video",
      "ano": 2026,
      "visualizacoes": 12,
      "ativo": 1,
      "criado_em": "2026-10-10T14:30:00.000Z"
    }
  ]
}
```

#### 3. Obter estatísticas do grupo
```bash
curl http://localhost:3000/api/public/estatisticas
```
Resposta (`200 OK`):
```json
{
  "estatisticas": {
    "id": 1,
    "quantidade_participantes": 48,
    "quantidade_torneios": 14,
    "ano_fundacao": 2019,
    "anos_de_atuacao": 7
  }
}
```

#### 4. Registrar visualização em mídia ou apoiador
```bash
curl -X PATCH http://localhost:3000/api/public/midias/1/visualizacao
```
Resposta (`200 OK`):
```json
{
  "id": 1,
  "visualizacoes": 13
}
```

### Códigos de Resposta HTTP e CORS

- **`200 OK`**: requisição processada com sucesso.
- **`400 Bad Request`**: parâmetro inválido (ex.: `:id` não numérico, `ano` fora de `1900..2200` ou `tipo_midia` diferente de `foto`/`video`).
- **`403 Forbidden`**: requisição bloqueada pela política de CORS em produção quando a origem não corresponde a `FRONTEND_URL` ou `APP_URL`.
- **`404 Not Found`**: rota `/api/*` inexistente ou registro não encontrado/inativo ao tentar incrementar visualização.
- **`503 Service Unavailable`**: erro de configuração ou conexão com o banco de dados (`DB_NOT_CONFIGURED`, `DB_AUTH_ERROR`, `DB_UNKNOWN_DATABASE`, `DB_MISSING_TABLE`, `DB_TLS_ERROR`, `DB_NETWORK_ERROR`, `DB_UNAVAILABLE`).

Métodos permitidos pelo CORS da API pública: `GET`, `PATCH` e `OPTIONS`.

---

## Testes e Verificações

O projeto possui uma suíte automatizada com **13 testes** cobrindo regras de mídia/URLs, normalizadores, configuração do banco, validação SQL contra injeção, política de CORS, auditoria de comandos permitidos no banco e rotas HTTP da API:

```bash
# Executar os testes automatizados (não exige conexão com banco externo)
npm test

# Verificar tipagem / sintaxe com TypeScript
npm run lint
```
