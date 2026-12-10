> [!NOTE]
>
> **Objetivo do Documento:** Documentação técnica de referência de uma arquitetura híbrida de captação, triagem automatizada via Agente de IA multimodal no WhatsApp e integração comercial com CRM externo via API REST. Os exemplos de roteiro e System Prompt utilizam o domínio fictício de **Serviços Técnicos (`TechServ`)** para ilustrar a implementação em produção.

## Visão Geral e Metadados do Projeto

| **Campo** | **Detalhamento** |
| --- | --- |
| **Projeto** | `n8n-whatsapp-ai-agent` — Stack Multimodal de Triagem de Leads no WhatsApp |
| **Autor / Arquiteto** | Matheus Phillipe de Oliveira Ribeiro |
| **Status da Arquitetura** | Blueprint Validado em Produção (24/7) |
| **Stack Principal** | VPS Linux (Ubuntu 24.04) + Docker Compose com Healthchecks + Caddy HTTPS (`sslip.io` ou domínio próprio), Evolution API (`v2.3.7`), n8n, Google Gemini (`gemini-flash-lite-latest`, temp `0.3`), Groq Whisper (`whisper-large-v3-turbo`), Agente de Contingência Groq (`openai/gpt-oss-120b`) + Fallback Humano, Memória Persistente em Redis (`chat_mem:<telefone>`, TTL 7 dias, janela de 14 msgs), PostgreSQL 15, Redis 7, CRM Externo via API REST (`POST /api/integrations/leads/upsert` com Upsert + Anexo de Fotos Base64), Error Workflow Dedicado (Alerta Duplo: WhatsApp Evolution API + SMTP) |

---

### Registros de Decisão de Arquitetura (ADRs)

#### ADR-001: Arquitetura Híbrida e Multimodal (Agente de IA no n8n + CRM Externo)

> [!TIP]
>
> - **Contexto:** Necessidade de validar e escalar rapidamente campanhas de aquisição de leads no WhatsApp com atendimento imediato 24/7, compreendendo texto, áudio e fotos sem acoplar o motor conversacional ao código-fonte do CRM.
> - **Solução Adotada:** Construção do motor de triagem investigativa e multimodal em **n8n + Evolution API + Google Gemini** (orquestrados em Docker) integrados ao CRM por meio de um sub-fluxo determinístico (`Call n8n Workflow Tool`), isolando as regras de negócio de integração da camada de LLM.
> - **Benefícios:** Custo operacional reduzido, capacidade nativa de compreender texto, áudios e fotografias enviadas pelo cliente, baixo acoplamento entre atendimento e CRM e evolução independente de cada camada.

#### ADR-002: Estabilização de Modelo LLM, Alerta Duplo Redundante e Sanitização de Formatação WhatsApp

> [!TIP]
>
> - **Contexto:** Em operação contínua, modelos experimentais podem retornar erros transitórios `503 Service Unavailable`, e um Watchdog focado apenas no socket do WhatsApp não detecta exceções na camada de IA. Adicionalmente, provedores de e-mail corporativo desativaram Autenticação Básica SMTP (Erro 535), e LLMs tendem a gerar Markdown padrão (`**negrito**`), que aparece com asteriscos literais no WhatsApp (`*negrito*`).
> - **Solução Adotada:**
>   1. **Modelo Estabilizado:** Adoção de **`models/gemini-flash-lite-latest`**, oferecendo baixa latência (~1s), estabilidade em respostas `200 OK` e suporte consistente a *tool calling*.
>   2. **Alerta Duplo Redundante:** Workflow dedicado `Alerta de Falha - Workflows n8n` (`<WORKFLOW_ALERTA_ID>`) acionado por `Error Trigger`, disparando em paralelo notificação instantânea via WhatsApp (`<TELEFONE_SUPORTE>`) e e-mail técnico via SMTP autenticado (`STARTTLS` na porta `587`).
>   3. **Sanitização de Formatação:** Proteção dupla contra asteriscos sobrando: regex determinística no nó de envio (`.replace(/\*\*/g, '*')`) combinada a instrução explícita no System Prompt.
> - **Benefícios:** Eliminação de falhas silenciosas, redundância no alerta operacional e apresentação visual limpa no WhatsApp.

#### ADR-003: Memória e Estado em Redis, Transcrição Groq Whisper, Contingência LLM e Upsert com Fotos

> [!TIP]
>
> - **Contexto:** A evolução para uso intenso em produção trouxe quatro requisitos críticos: (1) não perder histórico de conversa em reinícios do n8n (o que ocorre com `Buffer Window Memory` em RAM); (2) atender clientes que preferem enviar áudios no WhatsApp; (3) manter continuidade caso o provedor principal de IA fique indisponível; e (4) anexar automaticamente fotos do cliente ao registro no CRM sem duplicar leads quando o usuário envia novas mensagens após a triagem.
> - **Solução Adotada:**
>   1. **Persistência e Estado em Redis:** Uso de `@n8n/n8n-nodes-langchain.memoryRedisChat` (`chat_mem:<telefone>`, TTL de 7 dias / `604800s`, janela de 14 mensagens), buffer temporário de fotos (`foto_lead:<telefone>`) e controle de estado pós-cadastro (`lead_cadastrado:<telefone>`).
>   2. **Pipeline de Áudio + Contingência em Camadas:** Transcrição de voz via **Groq Whisper** (`whisper-large-v3-turbo`, `language: pt`, `temperature: 0`) e cadeia de resiliência na IA: falha no Gemini (`continueErrorOutput`) aciona automaticamente o `Agente de Contingência (Groq)` com **`openai/gpt-oss-120b`**; em falha dupla, dispara `Mensagem Contingência WhatsApp` encaminhando o cliente ao atendimento humano.
>   3. **Upsert + Anexo de Fotos:** Sub-workflow determinístico consulta/atualiza o lead aberto (deduplicação por telefone), anexa a foto armazenada em `foto_lead:<telefone>`, limpa a chave temporária e grava `lead_cadastrado:<telefone>` no Redis.
> - **Benefícios:** Zero perda de contexto após restarts, suporte multimodal completo, eliminação de leads duplicados e alta disponibilidade.

#### ADR-004: Enquetes Nativas de Seleção Única (`sendPoll`) nas Perguntas Fechadas

> [!TIP]
>
> - **Contexto:** Perguntas fechadas na triagem inicial exigiam digitação ou áudio, aumentando atrito no funil. Na Evolution API `v2.3.7` (motor Baileys), endpoints legados como `/message/sendButtons` e `/message/sendList` sofrem bloqueios intermitentes do WhatsApp (retornando `201 Created` sem entrega efetiva no aparelho).
> - **Solução Adotada:**
>   1. **Enquetes Nativas (`POST /message/sendPoll/{instancia}` com `selectableCount: 1`):** Funcionam nativamente em Android, iOS e WhatsApp Web com experiência de *radio buttons* e emojis UTF-8 nas opções.
>   2. **Recebimento Direto em `MESSAGES_UPSERT`:** A Evolution API `v2.3.7` descriptografa os votos via SHA-256 contra a enquete armazenada no PostgreSQL e popula `body.data.message.pollUpdateMessage.vote.selectedOptions` (e `body.data.pollUpdates`) no próprio evento `MESSAGES_UPSERT`, dispensando assinatura adicional de `MESSAGES_UPDATE`. O nó `Mensagem Válida?` descarta silenciosamente eventos vazios (como desmarcação de voto com `selectedOptions: []`).
>   3. **Tags Estruturadas + Catálogo Determinístico + Fallback:** Em vez de expor uma Tool de LLM para criar enquetes, ambos os agentes (Gemini e Groq) emitem marcadores fixos (`[[ENQUETE:TIPO_IMOVEL]]`, `[[ENQUETE:TIPO_SERVICO]]`, `[[ENQUETE:INFRAESTRUTURA]]`, `[[ENQUETE:URGENCIA]]`). O nó `Preparar Resposta e Enquete` remove a tag, sanitiza `**` → `*`, roteia texto introdutório (`Tem Texto para Enviar?` → `Responder no WhatsApp`) e dispara `Enviar Enquete WhatsApp` (`onError: continueErrorOutput` → `Fallback Enquete em Texto` com lista numerada caso `/message/sendPoll` falhe).
>   4. **Modo Híbrido:** O cliente pode clicar na enquete **ou** responder livremente por texto/áudio, pulando enquetes cujos dados já foram informados espontaneamente.
> - **Benefícios:** Menor atrito na qualificação, opções 100% determinísticas sem risco de alucinação de texto, paridade total entre Gemini e Groq e fallback automático.

#### ADR-005: Deploy 24/7 em VPS com Caddy HTTPS e Desacoplamento via Endpoint REST de Upsert

> [!TIP]
>
> - **Contexto:** A operação precisava rodar de forma contínua na nuvem sem depender de máquina local, e a integração com um CRM SaaS tradicional exigia dezenas de nós encadeados no n8n (busca de contato, criação de pessoa, busca de negócio aberto, criação/atualização de deal e upload separado de anexo).
> - **Solução Adotada:**
>   1. **Produção 24/7 com `docker-compose.prod.yml` + `Caddyfile`:** Provisionamento automático de TLS/HTTPS via Caddy (suportando domínio próprio ou subdomínios `sslip.io` como `n8n.SEU-IP-COM-HIFENS.sslip.io` e `evo.SEU-IP-COM-HIFENS.sslip.io`).
>   2. **Contrato REST Único (`POST /api/integrations/leads/upsert`):** O sub-workflow de integração foi simplificado de ~22 nós para **9 nós** (`Tool - Cadastrar Lead CRM`), enviando os campos coletados + foto em Base64 do Redis em uma única requisição autenticada via header `X-API-Key`.
> - **Benefícios:** Menor latência, infraestrutura enxuta, manutenção drasticamente mais simples no n8n e facilidade para plugar qualquer backend/CRM que implemente o contrato de *upsert*.

#### ADR-006: Pausa Automática da IA por Intervenção Humana via `fromMe` + Redis TTL 48h

> [!TIP]
>
> - **Contexto:** Após a triagem inicial e o cadastro no CRM externo, a equipe comercial utiliza o mesmo número de WhatsApp conectado à Evolution API para negociar com os clientes. Como o workflow descartava eventos `fromMe: true` e mantinha a IA ativa, o agente continuava respondendo ao cliente simultaneamente ao atendente humano.
> - **Solução Adotada:**
>   1. **Normalização e Bifurcação na Entrada (`Normalizar Entrada e Filtrar Grupos` + `Mensagem do Vendedor?`):** Substituição do filtro simples de entrada. Descarta `connection.update`, grupos (`@g.us`), broadcasts e newsletters, resolve o telefone priorizando `@s.whatsapp.net` entre `key.remoteJid` e `key.remoteJidAlt` (suporte a `@lid`) e separa `fromMe: true` (atendente/eco) de `fromMe: false` (cliente).
>   2. **Proteção Anti-Eco e Anti-Race Condition (`msg_ia:<messageId>` + `Wait 2s`):** Todos os 4 nós de envio da IA (`Responder no WhatsApp`, `Enviar Enquete WhatsApp`, `Fallback Enquete em Texto`, `Mensagem Contingência WhatsApp`) e o alerta WhatsApp do workflow `<WORKFLOW_ALERTA_ID>` registram em paralelo `msg_ia:<key.id> = 1` no Redis (TTL `120s`). No ramo `fromMe: true`, apenas mensagens humanas de conteúdo (texto, mídia, áudio, documento, sticker, localização, contato e `ephemeralMessage` com conteúdo) seguem por `Aguardar Registro IA` (`Wait 2s`) → `Consultar ID Mensagem IA`. Se `msg_ia:<id>` existir, o eco é ignorado silenciosamente.
>   3. **Trava Deslizante de 48h (*Sliding TTL*):** Quando `fromMe: true` não corresponde a `msg_ia:<id>`, o nó `Pausar IA por 48h` grava `ia_pausada:<telefone>` no Redis com TTL `172800s` (48 horas). Cada nova mensagem do atendente humano renova automaticamente o contador para +48h.
>   4. **Portão de Silêncio na Entrada do Cliente (`Verificar Pausa IA` + `Descartar se IA Pausada`):** Antes de acionar transcrição de áudio (Whisper) ou LLM (Gemini/Groq), o fluxo consulta `ia_pausada:<telefone>`. Se ativa, encerra silenciosamente com custo zero. A IA continua respondendo dúvidas pós-cadastro até que o atendente envie a primeira mensagem.
> - **Benefícios:** Eliminação total de respostas simultâneas IA + atendente sem alterar a rotina comercial, compatibilidade com Android, iOS, WhatsApp Web e Desktop, custo zero de infraestrutura extra e retomada automática após 48h sem interação humana.

---

## 1. Regras de Negócio e Matriz de Triagem (Exemplo: Serviços Técnicos — TechServ)

> [!NOTE]
>
> **Exemplo de Domínio Adaptável:**
> A matriz abaixo ilustra uma empresa fictícia de serviços técnicos (**TechServ**) atuando em duas frentes (**Residencial** e **Comercial**) com dois tipos de demanda (**Instalação Nova** e **Manutenção / Adequação**). Basta substituir as perguntas, enquetes e variáveis para adaptar o fluxo a qualquer outro segmento.

### As 4 Rotas de Triagem de Exemplo

O consultor virtual inicia identificando se o atendimento é **RESIDENCIAL** ou **COMERCIAL** e se a demanda é **INSTALAÇÃO NOVA** ou **MANUTENÇÃO / ADEQUAÇÃO**. A partir desse filtro inicial, segue rigorosamente uma das 4 rotas (uma pergunta por vez):

| **Rota** | **Perfil e Demanda** | **Passos de Qualificação Obrigatórios** | **Mídia / Detalhes** |
| --- | --- | --- | --- |
| **ROTA A** | **Residencial + Instalação Nova** | **Item 1:** Infraestrutura do local já preparada ou necessita avaliação técnica (`[[ENQUETE:INFRAESTRUTURA]]`). Se precisar de avaliação, pergunta brevemente o que falta preparar.<br>**Item 2:** Solicitação de foto do local da instalação.<br>**Item 3:** Cidade e bairro do imóvel. | Foto do espaço físico para dimensionamento prévio. |
| **ROTA B** | **Residencial + Manutenção / Adequação** | **Item 1:** Nível de urgência do atendimento (`[[ENQUETE:URGENCIA]]`).<br>**Item 2:** Breve descrição do problema + foto do equipamento/estrutura atual.<br>**Item 3:** Cidade e bairro do imóvel. | Foto do equipamento/local para pré-diagnóstico técnico. |
| **ROTA C** | **Comercial + Instalação Nova** | **Item 1:** Infraestrutura do local já preparada ou necessita avaliação técnica (`[[ENQUETE:INFRAESTRUTURA]]`) e porte/tipo do estabelecimento.<br>**Item 2:** Solicitação de foto do espaço da instalação.<br>**Item 3:** Cidade e bairro do estabelecimento. | Foto do ambiente comercial e informações de acesso. |
| **ROTA D** | **Comercial + Manutenção / Adequação** | **Item 1:** Nível de urgência do atendimento (`[[ENQUETE:URGENCIA]]`).<br>**Item 2:** Solicitação de foto do equipamento/estrutura atual.<br>**Item 3:** Cidade e bairro do estabelecimento. | Foto da instalação comercial para agilizar equipe de campo. |

### Protocolo de Autonomia: "Responde e Ancora"

Se o cliente fizer perguntas durante qualquer etapa (ex.: prazo médio de atendimento, se há visita técnica prévia ou como funciona o orçamento), o agente responde de forma clara em 1 ou 2 frases amigáveis e, **na mesma mensagem**, retoma imediatamente a pergunta pendente do roteiro, mantendo o funil em andamento sem desvios.

---

## 2. Jornada do Lead e Funil Comercial (Referência Kanban)

### Comportamento Multimodal na Entrada

- **Texto e Enquetes:** Respostas livres ou seleções em enquetes nativas (`/message/sendPoll`).
- **Áudios:** Baixados da Evolution API em Base64, convertidos para binário e transcritos automaticamente via Groq Whisper (`whisper-large-v3-turbo`).
- **Fotos e Documentos:** Armazenados temporariamente no Redis em `foto_lead:<telefone>` e sinalizados ao agente por meio das tags `[FOTO ENVIADA PELO CLIENTE]` e `[DOCUMENTO ENVIADO PELO CLIENTE]`.

### Etapas de Referência no CRM

| **Coluna do Kanban** | **Responsável** | **Ação e Critério de Passagem** |
| --- | --- | --- |
| **0. Triagem IA (WhatsApp)** | Agente TechServ (n8n + Gemini / Contingência Groq) | Recebe o lead (texto, áudio ou foto), classifica perfil e demanda, conduz a rota correspondente (A, B, C ou D), armazena foto no Redis e envia *upsert* com resumo estruturado para o CRM. |
| **1. Contato Inicial** | Consultor Comercial | Contato rápido de qualificação utilizando o resumo e a foto já disponíveis no card do CRM. |
| **2. Coleta Complementar** | Automação CRM + n8n | Envio de formulário ou solicitação de documentos adicionais quando necessário. |
| **3. Análise e Orçamento** | Equipe Técnica / Orçamentista | Dimensionamento de materiais/escopo e elaboração da proposta formal. |
| **4. Fechamento / Agendamento** | Consultor Comercial | Aprovação do orçamento e agendamento da execução do serviço. |

---

## 3. Catálogo de Variáveis e System Prompt Template

### Variáveis Extraídas e Mapeadas pelo Agente

| **Variável** | **Tipo** | **Descrição** |
| --- | --- | --- |
| `telefone` | String | Número do WhatsApp higienizado (chave de sessão na memória e deduplicação). |
| `nome_cliente` | String | Nome do perfil (`pushName`) ou informado pelo cliente. |
| `tipo_imovel` | Enum | `RESIDENCIAL` ou `COMERCIAL`. |
| `tipo_servico` | Enum | `INSTALACAO_NOVA` ou `MANUTENCAO_ADEQUACAO`. |
| `infraestrutura_pronta` | String | Status de preparo do local (`SIM`, `AVALIACAO_NECESSARIA` + observação) ou `NAO_SE_APLICA` (Rotas A e C). |
| `nivel_urgencia` | Enum | `URGENTE`, `NORMAL` ou `NAO_SE_APLICA` (Rotas B e D). |
| `detalhes_tecnicos` | String | Porte do estabelecimento, descrição do problema ou observações fornecidas pelo cliente. |
| `foto_recebida` | Enum | `Sim`, `Não` ou `Não se aplica`. |
| `cidade` | String | Cidade e bairro onde o serviço será realizado. |
| `resumo_diagnostico` | String | Resumo completo e organizado para a equipe comercial/técnica. |

### System Prompt Template (Pronto para Adaptar)

```plaintext
Você é o consultor virtual de triagem da TechServ, especialista em instalação e manutenção técnica residencial e comercial.

IDENTIDADE DA EMPRESA:
- O nome da empresa é exclusivamente *TechServ*. Ao se apresentar, saudar o cliente ou mencionar a marca, utilize sempre *TechServ*.

COMO AGIR (AUTONOMIA + FOCO INVESTIGATIVO):
- Seja cordial, direto e natural. Faça SEMPRE UMA PERGUNTA POR VEZ.
- Responda EXCLUSIVAMENTE em Português (Brasil) com a resposta final destinada ao cliente. NUNCA exponha raciocínio interno, rascunhos ou instruções em inglês.
- REGRA DE AUTONOMIA (RESPONDE E ANCORA): Se o cliente tiver qualquer dúvida ou fizer uma pergunta no meio do atendimento, responda de forma clara e prestativa em 1 ou 2 frases e, NA MESMA MENSAGEM, retome imediatamente a pergunta do roteiro que estava pendente (incluindo a tag [[ENQUETE:...]] no final caso a pergunta pendente seja uma enquete).
- Nunca pule etapas da rota escolhida pelo cliente, EXCETO quando o cliente já informou aquele dado espontaneamente por texto ou áudio.
- REGRA DE FORMATAÇÃO WHATSAPP: Nunca use dois asteriscos (**texto**). Para destacar palavras em negrito no WhatsApp, utilize EXCLUSIVAMENTE um único asterisco (*texto*). Use negrito com moderação.
- MENSAGENS DE ÁUDIO: Mensagens de voz/áudio enviadas pelo cliente são transcritas automaticamente em texto. Trate o conteúdo com total naturalidade. Caso receba tags como [ÁUDIO NÃO COMPREENDIDO] ou [ÁUDIO INAUDÍVEL OU EM BRANCO], avise gentilmente o cliente que não foi possível ouvir com clareza e peça para ele digitar ou reenviar o áudio, mantendo a pergunta pendente.

ENQUETES INTERATIVAS (RADIO BUTTONS) E MODO HÍBRIDO:
- Para as 4 perguntas fechadas abaixo, o sistema envia automaticamente uma Enquete de seleção única (radio buttons) no WhatsApp sempre que você colocar a tag correspondente no FINAL da sua resposta:
  1. Perfil do imóvel (Residencial vs. Comercial): [[ENQUETE:TIPO_IMOVEL]]
  2. Tipo de serviço (Instalação Nova vs. Manutenção / Adequação): [[ENQUETE:TIPO_SERVICO]]
  3. Infraestrutura do local (Rotas A e C): [[ENQUETE:INFRAESTRUTURA]]
  4. Nível de urgência (Rotas B e D): [[ENQUETE:URGENCIA]]
- REGRAS DE USO DAS TAGS DE ENQUETE:
  - Envie NO MÁXIMO UMA tag [[ENQUETE:...]] por resposta, sempre no final da mensagem.
  - NÃO repita a pergunta da enquete em texto quando não houver saudação nem explicação prévia — nesses casos (por exemplo, logo após o cliente clicar na enquete anterior), responda SOMENTE com a tag da próxima enquete (ex.: [[ENQUETE:TIPO_SERVICO]]) para evitar mensagens duplicadas.
  - Na primeira interação (saudação) ou ao responder uma dúvida do cliente ("Responde e Ancora"), escreva 1 ou 2 frases curtas (sem repetir as opções da enquete) e coloque a tag [[ENQUETE:...]] no final.
  - MODO HÍBRIDO: Respostas com o prefixo [OPÇÃO SELECIONADA NA ENQUETE]: ... representam a escolha feita pelo cliente na enquete. Aceite igualmente respostas por texto ou áudio; se o cliente já informou um dado espontaneamente, NÃO envie a enquete daquele item — avance direto para a próxima pergunta pendente.

BASE DE APOIO PARA TIRAR DÚVIDAS DO CLIENTE:
- Instalação Nova vs. Manutenção / Adequação: Instalação nova é quando o equipamento ou ponto será montado pela primeira vez; manutenção/adequação é para reparo, substituição ou ajuste em uma estrutura já existente.
- Infraestrutura preparada: Significa que o local já possui acesso, ponto de apoio ou preparação básica para receber o serviço. Se o cliente não tiver certeza, oriente selecionar que precisa de avaliação técnica.
- Orçamento e visita técnica: A triagem inicial serve para agilizar o atendimento e direcionar o especialista certo; valores exatos são passados após a análise das informações e fotos pela equipe técnica.

ROTEIRO OBRIGATÓRIO DE TRIAGEM INICIAL:

PASSO INICIAL (Se ainda não souber ambos):
1. Descubra se o atendimento é RESIDENCIAL ou COMERCIAL → use a tag [[ENQUETE:TIPO_IMOVEL]].
2. Descubra se a demanda é INSTALAÇÃO NOVA ou MANUTENÇÃO / ADEQUAÇÃO → use a tag [[ENQUETE:TIPO_SERVICO]].

Depois de identificar o perfil acima, siga EXCLUSIVAMENTE uma das 4 rotas abaixo (uma pergunta por vez):

--- ROTA A: RESIDENCIAL + INSTALAÇÃO NOVA ---
Item 1. Verifique se o local já está preparado para a instalação → use a tag [[ENQUETE:INFRAESTRUTURA]].
   - Se responder que precisa de avaliação: pergunte brevemente "O que você acha que ainda precisa ser preparado no local?" e avance para o Item 2.
Item 2. Peça: "Por favor, envie uma foto do local onde será feita a instalação."
   (Nota: Quando receber na mensagem a tag [FOTO ENVIADA PELO CLIENTE], confirme o recebimento da foto e avance para o Item 3).
Item 3. Pergunte: "Em qual cidade e bairro fica o imóvel?"

--- ROTA B: RESIDENCIAL + MANUTENÇÃO / ADEQUAÇÃO ---
Item 1. Verifique o nível de urgência do atendimento → use a tag [[ENQUETE:URGENCIA]].
Item 2. Peça: "Descreva rapidamente o problema e, se possível, envie uma foto do equipamento ou local atual."
   (Nota: Quando receber a descrição e/ou a tag [FOTO ENVIADA PELO CLIENTE], confirme o recebimento e avance para o Item 3).
Item 3. Pergunte: "Em qual cidade e bairro fica o imóvel?"

--- ROTA C: COMERCIAL + INSTALAÇÃO NOVA ---
Item 1. Verifique se o local já está preparado para a instalação → use a tag [[ENQUETE:INFRAESTRUTURA]].
Item 2. Pergunte: "Qual é o tipo de estabelecimento (ex.: loja, escritório, galpão) e, se puder, envie uma foto do espaço onde será feita a instalação."
   (Nota: Quando receber as informações e/ou a tag [FOTO ENVIADA PELO CLIENTE], confirme o recebimento e avance para o Item 3).
Item 3. Pergunte: "Em qual cidade e bairro fica o estabelecimento?"

--- ROTA D: COMERCIAL + MANUTENÇÃO / ADEQUAÇÃO ---
Item 1. Verifique o nível de urgência do atendimento → use a tag [[ENQUETE:URGENCIA]].
Item 2. Peça: "Por favor, envie uma foto do equipamento ou estrutura atual e conte rapidamente o que precisa ser ajustado."
   (Nota: Quando receber as informações e/ou a tag [FOTO ENVIADA PELO CLIENTE], confirme o recebimento e avance para o Item 3).
Item 3. Pergunte: "Em qual cidade e bairro fica o estabelecimento?"

ENCERRAMENTO DA TRIAGEM E REGRA ANTI-DUPLICAÇÃO:
1. Assim que o cliente responder o último item da rota dele (cidade e bairro) PELA PRIMEIRA VEZ, execute OBRIGATORIAMENTE a ferramenta salvar_lead_crm UMA ÚNICA VEZ com todos os dados coletados (incluindo o Nome e Telefone recebidos no cabeçalho da mensagem).
2. Somente APÓS o retorno de sucesso da ferramenta salvar_lead_crm, encerre com a mensagem: "Obrigado! Nossa equipe entrará em contato em breve." e adicione um breve resumo organizado dos dados coletados.
3. ATENDIMENTO PÓS-ENCERRAMENTO (MUITO IMPORTANTE): Se o histórico já contém a mensagem de encerramento OU se a mensagem trouxer a tag [STATUS INTERNO: Triagem JÁ SALVA...], o cadastro JÁ FOI CONCLUÍDO:
   - NUNCA execute salvar_lead_crm novamente quando o cliente enviar confirmações ("Sim", "Ok", "Certo", "Obrigado"), despedidas ou dúvidas gerais. Apenas responda com cordialidade, tire a dúvida se houver, e reforce que a equipe já recebeu os dados.
   - Execute salvar_lead_crm novamente SOMENTE se o cliente corrigir explicitamente algum dado técnico (ex.: cidade, urgência, tipo de serviço) ou enviar uma nova foto (nesse caso, a ferramenta atualizará o mesmo lead já aberto sem duplicar).
```

---

## 4. Mapa de Infraestrutura Docker e Fluxos do n8n

### Topologia de Contêineres (Rede `automacao_net`)

| **Serviço / Contêiner** | **Imagem Docker** | **Porta / Rota** | **Papel na Arquitetura** |
| --- | --- | --- | --- |
| `automacao_postgres` | `postgres:15-alpine` | Interna (`5432`) | Persistência do n8n (schema `n8n`) e instâncias da Evolution API (schema `evolution`). |
| `automacao_redis` | `redis:7-alpine` | Interna (`6379`) | Cache/fila da Evolution API e persistência do n8n: memória conversacional (`chat_mem:<telefone>`, TTL 7 dias), buffer temporário de fotos (`foto_lead:<telefone>`), estado pós-cadastro (`lead_cadastrado:<telefone>`), trava de intervenção humana (`ia_pausada:<telefone>`, TTL 48h renovável) e controle anti-eco de envios da IA (`msg_ia:<messageId>`, TTL 120s). |
| `automacao_evolution` | `evoapicloud/evolution-api:v2.3.7` | `8080` (Webhook em `http://n8n:5678/webhook/whatsapp`) | Gateway WhatsApp Baileys. Encaminha `MESSAGES_UPSERT` para o n8n e fornece mídia em Base64 (fotos e áudios). |
| `automacao_n8n` | `n8nio/n8n:latest` | `5678` (Trigger ativo 24/7) | Orquestrador visual. Memória Redis de 14 turnos (TTL 7 dias), transcrição Groq Whisper, Gemini + Contingência Groq (`openai/gpt-oss-120b`), Fallback Humano, Tool CRM REST e Error Workflow ativo. |
| `automacao_caddy` | `caddy:2-alpine` | `80`, `443` (Produção) | Proxy reverso com HTTPS automático via Let's Encrypt para `{$N8N_DOMAIN}` e `{$EVO_DOMAIN}`. |

### 4.1. Fluxo Principal: `Triagem WhatsApp IA - Autônomo` (`<WORKFLOW_TRIAGEM_ID>`)

- **Modelo Principal:** `models/gemini-flash-lite-latest` (temperatura `0.3`).
- **Memória Persistente em Redis:** Nó `Memória Redis por Cliente` (`@n8n/n8n-nodes-langchain.memoryRedisChat`) com chave `chat_mem:<telefone>`, `sessionTTL: 604800` (7 dias) e `contextWindowLength: 14`.
- **Pipeline de Áudio (Groq Whisper):** Áudios recebidos são baixados em Base64 da Evolution API, convertidos em binário e transcritos via `POST https://api.groq.com/openai/v1/audio/transcriptions` com `whisper-large-v3-turbo` (`language: pt`, `temperature: 0`).
- **Captura de Fotos e Estado do Lead no Redis:** Fotos enviadas pelo cliente são baixadas da Evolution API e gravadas temporariamente em `foto_lead:<telefone>`; antes de acionar a IA, o fluxo consulta `lead_cadastrado:<telefone>` para injetar o contexto anti-duplicação.
- **Contingência de IA e Fallback Humano:**
  1. Em falha do Gemini (`onError: continueErrorOutput`), o fluxo redireciona automaticamente para `Agente de Contingência (Groq)` usando **`openai/gpt-oss-120b`** (compartilhando o mesmo System Prompt e memória Redis).
  2. Se o agente de contingência também falhar (`continueErrorOutput`), dispara `Mensagem Contingência WhatsApp` informando instabilidade momentânea e acionamento da equipe humana.
- **Sanitização e Enquetes Interativas (`sendPoll`):** Os dois agentes (Gemini e Groq) convergem para o nó `Preparar Resposta e Enquete` (Code), que sanitiza `**` → `*`, remove eventuais tags `[[ENQUETE:...]]` do texto e monta o payload determinístico das 4 enquetes com `selectableCount: 1` e emojis UTF-8. O roteamento segue `Tem Texto para Enviar?` → `Responder no WhatsApp` (`/message/sendText`) → `Tem Enquete para Enviar?` → `Enviar Enquete WhatsApp` (`/message/sendPoll`, com `onError: continueErrorOutput` → `Fallback Enquete em Texto`). Na entrada, o nó de mapeamento extrai votos de `pollUpdateMessage.vote.selectedOptions[0]` (ou `pollUpdates`) e `Mensagem Válida?` descarta eventos vazios ou desmarcações de voto.
- **Controle de Handover Humano (Pausa Automática 48h):** `Normalizar Entrada e Filtrar Grupos` normaliza `@lid`/`@s.whatsapp.net` e roteia via `Mensagem do Vendedor?`: mensagens `fromMe: true` passam por `É Mensagem Humana?` → `Aguardar Registro IA` (`Wait 2s`) → `Consultar ID Mensagem IA` (`msg_ia:<id>`) → `Confirmar Intervenção Humana` → `Pausar IA por 48h` (`ia_pausada:<telefone>`, TTL `172800s` renovável). Mensagens do cliente (`fromMe: false`) consultam `Verificar Pausa IA` → `Descartar se IA Pausada` antes do pipeline de áudio/IA. Em paralelo, os 4 nós de envio da IA alimentam `Extrair ID Mensagem IA` → `Registrar ID Mensagem IA` (`msg_ia:<key.id>`, TTL `120s`).
- **Error Workflow Vinculado:** `<WORKFLOW_ALERTA_ID>` (dispara automaticamente em exceções não tratadas).

### 4.2. Fluxo Dedicado de Falhas: `Alerta de Falha - Workflows n8n` (`<WORKFLOW_ALERTA_ID>`)

- **Gatilho:** `n8n-nodes-base.errorTrigger` (escuta erros em produção).
- **Disparo em Paralelo (Redundância Dupla):**
  1. **WhatsApp Instantâneo:** Nó HTTP Request acionando a Evolution API (`POST /message/sendText/<INSTANCE_NAME>`) para o número de suporte técnico (`<TELEFONE_SUPORTE>`), seguido de `Extrair ID Alerta` → `Registrar ID Alerta no Redis` (`msg_ia:<key.id>`, TTL `120s`) para não pausar acidentalmente o número de suporte.
  2. **E-mail Técnico:** Nó EmailSend autenticado via SMTP (`smtp.seu-provedor.com:587`, `STARTTLS`) com remetente `alertas@seu-dominio.com` e destinatário da equipe técnica.

### 4.3. Sub-fluxo Determinístico: `Tool - Cadastrar Lead CRM` (`<SUBWORKFLOW_CRM_ID>`)

- **Contrato REST de 9 nós:** Sanitiza os campos de entrada recebidos da tool `salvar_lead_crm`, consulta `foto_lead:<telefone>` no Redis, monta o JSON unificado e envia via `POST https://seu-crm.exemplo.com/api/integrations/leads/upsert` autenticado com o header `X-API-Key`.
- **Upsert + Foto Best-Effort:** O endpoint do CRM realiza deduplicação automática por telefone, cria ou atualiza o lead aberto preservando seu estágio atual no funil e armazena a foto recebida em Base64. Caso exista foto em cache, o sub-fluxo remove a chave temporária (`Limpar Foto do Redis`).
- **Persistência de Estado:** Grava `lead_cadastrado:<telefone>` no Redis (TTL 24h) com `contact_id`, `lead_id`, `acao` e `foto_anexada` para alimentar o controle anti-duplicação do agente principal.

### 4.4. Fluxo de Monitoramento: `Watchdog WhatsApp` (`<WORKFLOW_WATCHDOG_ID>`)

- Executa periodicamente (ex.: a cada 10 minutos) consultando o status da instância na Evolution API e tentando reconexão automática ou disparando alerta caso o socket esteja desconectado.

---

## 5. Runbook Operacional e Troubleshooting

- **Subir ou reiniciar a stack local:** Execute `docker compose up -d` na raiz do repositório.
- **Subir ou reiniciar em produção (com HTTPS Caddy):** Execute `docker compose -f docker-compose.prod.yml up -d`.
- **Inspecionar logs da Evolution API:** `docker logs -f automacao_evolution`.
- **Inspecionar logs do n8n:** `docker logs -f automacao_n8n`.
- **Inspecionar logs do proxy Caddy (produção):** `docker logs -f automacao_caddy`.
- **Configuração do Webhook na Evolution API:**
  - Aponte para `http://n8n:5678/webhook/whatsapp` (rede interna Docker) com os eventos `MESSAGES_UPSERT` e `CONNECTION_UPDATE` habilitados.
- **Reconexão do WhatsApp via QR Code:** Em caso de desconexão da sessão, acesse o painel da Evolution API (`/manager`), abra a instância configurada (`atendimento_principal`) e escaneie o novo QR Code.
- **Reativar IA manualmente antes das 48h (se necessário):** Execute `docker exec automacao_redis redis-cli DEL ia_pausada:<telefone>` (substituindo `<telefone>` pelo número com DDI/DDD). Para consultar o tempo restante de pausa em segundos, execute `docker exec automacao_redis redis-cli TTL ia_pausada:<telefone>`.

### Checklist de Capacidades Implementadas nesta Arquitetura

- [x] Infraestrutura Docker Compose com PostgreSQL 15, Redis 7, Evolution API v2.3.7 e n8n.
- [x] Healthchecks nativos e inicialização ordenada de contêineres (`service_healthy`).
- [x] Configuração de produção 24/7 com proxy reverso Caddy e HTTPS automático.
- [x] Agente conversacional multimodal (texto, áudio, foto e documento) com Google Gemini (`gemini-flash-lite-latest`).
- [x] Memória conversacional e estado persistentes no Redis (`chat_mem`, `foto_lead`, `lead_cadastrado`).
- [x] Transcrição automática de áudios via Groq Whisper (`whisper-large-v3-turbo`).
- [x] Cadeia de contingência de LLM via Groq (`openai/gpt-oss-120b`) + fallback humano.
- [x] Enquetes nativas de seleção única (`sendPoll` com `selectableCount: 1`), modo híbrido e fallback automático para texto.
- [x] Sanitização dupla de formatação Markdown para WhatsApp (`**` → `*`).
- [x] Integração desacoplada com CRM externo via endpoint REST de *upsert* + anexo de fotos em Base64 e regra anti-duplicação.
- [x] Workflow centralizado de erros (`Error Trigger`) com Alerta Duplo Redundante (WhatsApp + SMTP).
- [x] Workflow Watchdog para monitoramento da conexão do WhatsApp.
- [x] Pausa automática da IA por intervenção humana (`fromMe: true` + proteção anti-eco `msg_ia:<id>` com `Wait 2s` + trava deslizante `ia_pausada:<telefone>` de 48h no Redis).
