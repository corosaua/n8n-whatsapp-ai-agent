# n8n WhatsApp AI Agent — Stack Multimodal de Triagem de Leads

Arquitetura de referência para captação, triagem conversacional automatizada via **Agente de IA no WhatsApp** e integração comercial com CRM via API REST. Projetada para rodar 24/7 com **Docker Compose**, **n8n**, **Evolution API**, **PostgreSQL**, **Redis** e **Caddy HTTPS**.

> **Nota:** Os fluxos de triagem, rotas e o System Prompt documentados neste repositório utilizam uma empresa fictícia de **Serviços Técnicos (`TechServ`)** como exemplo concreto, facilmente adaptável para qualquer nicho de atendimento comercial ou suporte.

## Visão Geral da Arquitetura

O atendimento inicial dos leads é conduzido 24/7 por um agente conversacional multimodal (texto, áudios transcritos via **Groq Whisper**, fotos e documentos) executado em **n8n + Google Gemini**, com contingência automática via **Groq (`openai/gpt-oss-120b`)** e fallback humano, memória e estado persistidos em **Redis**, gateway WhatsApp via **Evolution API** e integração direta de *upsert* + anexo de fotos com um **CRM Externo via API REST**.

```mermaid
flowchart LR
    WA["WhatsApp (Cliente)"] <--> EVO["Evolution API v2.3.7\n(:8080)"]
    EVO <--> N8N["n8n Orquestrador\n(:5678)"]
    N8N <--> AI["Google Gemini\n(gemini-flash-lite-latest)"]
    N8N -. "Áudio" .-> WHISPER["Groq Whisper\n(whisper-large-v3-turbo)"]
    N8N -. "Contingência IA" .-> GROQ["Groq LLM\n(openai/gpt-oss-120b)"]
    N8N --> CRM["CRM Externo\n(API REST — Upsert + Fotos)"]
    N8N -. "Error Trigger" .-> ALERT["Alerta Duplo\n(WhatsApp + SMTP)"]
    EVO --> PG[("PostgreSQL 15\nschema: evolution")]
    N8N --> PG2[("PostgreSQL 15\nschema: n8n")]
    EVO --> REDIS[("Redis 7\nCache / Fila / Memória")]
    N8N <--> REDIS
```

## Principais Recursos da Arquitetura

- **Atendimento Multimodal:** Processa mensagens de texto, áudios (transcritos com `whisper-large-v3-turbo`), fotos (armazenadas em buffer no Redis e anexadas ao CRM em Base64) e documentos.
- **Resiliência de IA em Camadas:** Modelo principal (`gemini-flash-lite-latest`) com failover automático para modelo de contingência na Groq (`openai/gpt-oss-120b`) e fallback para atendimento humano em caso de indisponibilidade dupla.
- **Enquetes Nativas no WhatsApp (`sendPoll`):** Perguntas fechadas enviadas como enquetes de seleção única (*radio buttons*) com emojis UTF-8, modo híbrido (aceita resposta por clique, texto ou áudio) e fallback automático para lista em texto.
- **Memória e Anti-Duplicação em Redis:** Histórico conversacional persistido por telefone (`chat_mem:<telefone>`, TTL de 7 dias), buffer de mídia (`foto_lead:<telefone>`) e controle de estado pós-cadastro (`lead_cadastrado:<telefone>`).
- **Pausa Automática por Intervenção Humana (Handover):** Detecta mensagens enviadas manualmente pela equipe comercial no mesmo WhatsApp (`fromMe: true`), diferencia envios da própria IA via controle anti-eco (`msg_ia:<messageId>`, TTL `120s` + `Wait 2s`) e ativa uma trava deslizante de 48h no Redis (`ia_pausada:<telefone>`, TTL `172800s` renovável), evitando respostas simultâneas entre IA e atendente.
- **Observabilidade e Continuidade:** Workflow dedicado de erros (`Error Trigger`) com alerta duplo redundante (WhatsApp + SMTP) e Watchdog para monitoramento/reconexão da sessão WhatsApp.
- **Pronto para Desenvolvimento e Produção:** Compose dedicado para ambiente local e Compose de produção com **Caddy** fornecendo HTTPS automático (Let's Encrypt).

## Stack e Serviços Docker

Todos os serviços são orquestrados na rede interna `automacao_net`, com `healthcheck` e inicialização ordenada (`condition: service_healthy`):

| Serviço / Contêiner | Imagem | Porta | Ambiente | Função |
| --- | --- | --- | --- | --- |
| `automacao_postgres` | `postgres:15-alpine` | Interna (`5432`) | Local / Prod | Persistência do n8n (schema `n8n`) e da Evolution API (schema `evolution`). |
| `automacao_redis` | `redis:7-alpine` | Interna (`6379`) | Local / Prod | Cache/fila da Evolution API e persistência do n8n: memória conversacional (`chat_mem:<telefone>`), buffer de fotos (`foto_lead:<telefone>`), estado pós-cadastro (`lead_cadastrado:<telefone>`), trava de intervenção humana (`ia_pausada:<telefone>`, TTL 48h renovável) e controle anti-eco (`msg_ia:<messageId>`, TTL 120s). |
| `automacao_evolution` | `evoapicloud/evolution-api:v2.3.7` | `8080:8080` (Local) | Local / Prod | Gateway WhatsApp (Baileys) com webhook para o n8n e download de mídias (fotos e áudios). |
| `automacao_n8n` | `n8nio/n8n:latest` | `5678:5678` (Local) | Local / Prod | Orquestração do Agente de IA (Gemini + Groq Whisper + contingência Groq + fallback humano), memória Redis, integração CRM REST, Watchdog e workflow de alertas. |
| `automacao_caddy` | `caddy:2-alpine` | `80` / `443` | Produção | Proxy reverso com emissão e renovação automática de certificados TLS/HTTPS. |

## Exemplo de Rotas de Triagem (Domínio de Referência: Serviços Técnicos)

No template documentado em [`docs/arquitetura.md`](./docs/arquitetura.md), o agente classifica o atendimento pelo perfil do imóvel (**Residencial** ou **Comercial**) e pelo tipo de demanda (**Instalação Nova** ou **Manutenção / Adequação**), conduzindo uma pergunta por vez. As **4 perguntas fechadas** são enviadas como **Enquetes de seleção única** via `/message/sendPoll` (`selectableCount: 1`), mantendo **modo híbrido**:

| Rota | Perfil + Demanda | Principais Dados Coletados |
| --- | --- | --- |
| **Rota A** | Residencial + Instalação Nova | Preparo da infraestrutura do local, foto do espaço para instalação e cidade/bairro. |
| **Rota B** | Residencial + Manutenção / Adequação | Nível de urgência, breve relato + foto do equipamento/estrutura atual e cidade/bairro. |
| **Rota C** | Comercial + Instalação Nova | Porte do estabelecimento, preparo da infraestrutura, foto do espaço e cidade/bairro. |
| **Rota D** | Comercial + Manutenção / Adequação | Nível de urgência, foto da instalação/equipamento atual e cidade/bairro. |

Ao concluir a rota, o agente aciona a ferramenta `salvar_lead_crm`, criando ou atualizando o lead (com foto em Base64 recuperada do Redis) no CRM externo via API REST antes de encerrar a triagem.

## Estrutura do Repositório

```text
.
├── docker-compose.yml        # Orquestração local (Postgres, Redis, Evolution API e n8n)
├── docker-compose.prod.yml   # Orquestração de produção com Caddy HTTPS automático
├── Caddyfile                 # Configuração de proxy reverso e TLS do Caddy
├── .env.example              # Modelo das variáveis de ambiente necessárias
├── .gitignore                # Proteção contra commit de .env, chaves e logs de depuração
├── LICENSE                   # Licença MIT
├── README.md                 # Visão geral e guia de setup rápido
└── docs/
    └── arquitetura.md        # Documentação técnica completa (ADRs, System Prompt template e runbook)
```

> Arquivos sensíveis como `.env`, certificados (`*.pem`, `*.key`) e a pasta `logs/` são ignorados intencionalmente pelo Git (`.gitignore`) e nunca devem ser commitados.

## Como Executar

### Pré-requisitos

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (ou Docker Engine + Docker Compose v2)

### Ambiente Local (Desenvolvimento)

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/corosaua/n8n-whatsapp-ai-agent.git
   cd n8n-whatsapp-ai-agent
   ```

2. **Configure as variáveis de ambiente:**
   Copie o arquivo de exemplo e preencha com credenciais fortes:
   ```bash
   # PowerShell (Windows)
   Copy-Item .env.example .env

   # Linux / macOS
   cp .env.example .env
   ```

   Variáveis esperadas no `.env`:
   - `POSTGRES_USER`: usuário do PostgreSQL.
   - `POSTGRES_PASSWORD`: senha forte do PostgreSQL (compartilhada entre Postgres, Evolution API e n8n).
   - `POSTGRES_DB`: nome do banco de dados (ex.: `automacao`).
   - `EVOLUTION_API_KEY`: chave de autenticação da Evolution API.
   - `N8N_DOMAIN` e `EVO_DOMAIN`: domínios usados apenas no deploy de produção com Caddy.

3. **Suba os contêineres:**
   ```bash
   docker compose up -d
   ```

4. **Acesse os painéis locais:**
   - **n8n:** `http://localhost:5678`
   - **Evolution API Manager:** `http://localhost:8080/manager`

### Ambiente de Produção (VPS com HTTPS Automático)

Em uma VPS Linux com portas `80` e `443` liberadas e DNS apontado (domínio próprio ou `sslip.io`):

1. Defina `N8N_DOMAIN` e `EVO_DOMAIN` no arquivo `.env`.
2. Suba a stack de produção:
   ```bash
   docker compose -f docker-compose.prod.yml up -d
   ```
3. O Caddy provisionará automaticamente os certificados TLS para ambos os subdomínios e encaminhará o tráfego interno para `n8n:5678` e `evolution-api:8080`.

## Operação e Troubleshooting

```bash
# Verificar status e healthchecks dos contêineres
docker compose ps

# Acompanhar logs em tempo real
docker logs -f automacao_n8n
docker logs -f automacao_evolution

# Parar os serviços (mantendo os volumes de dados)
docker compose down
```

- **Webhook interno Docker:** na Evolution API, configure o webhook apontando para `http://n8n:5678/webhook/whatsapp` (eventos `MESSAGES_UPSERT` e `CONNECTION_UPDATE`).
- **Reconexão do WhatsApp:** acesse o Evolution API Manager, selecione a instância configurada e escaneie o QR Code (o workflow Watchdog no n8n também monitora a conexão automaticamente).
- **Reativar IA manualmente antes das 48h (handover humano):** execute `docker exec automacao_redis redis-cli DEL ia_pausada:<telefone>` para liberar o atendimento imediatamente ou `docker exec automacao_redis redis-cli TTL ia_pausada:<telefone>` para consultar o tempo restante em segundos.

## Documentação Completa

Para detalhes aprofundados — incluindo Registros de Decisão de Arquitetura (ADRs), template completo de System Prompt, catálogo de variáveis, contrato de integração com CRM, fluxo de enquetes `sendPoll` e runbook operacional — consulte [`docs/arquitetura.md`](./docs/arquitetura.md).

## Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](./LICENSE) para mais informações.
