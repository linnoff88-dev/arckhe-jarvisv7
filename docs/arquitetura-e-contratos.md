# Jarvis v7 — arquitetura e contratos propostos

Status: desenho para implementaçêo; tipos, caminhos e rotas abaixo ainda nêo existem. O objetivo é manter o projeto compreensível para quem quer reproduzi-lo e criar extensões.

## Stack e fronteiras

Proposta: TypeScript no núcleo e no servidor, React na interface, Fastify para HTTP/eventos, SQLite para estado local e arquivos comuns para documentos e mídia. Uma linguagem principal reduz conversões entre contratos da interface, ferramentas e adaptadores. É uma escolha de projeto, nêo uma exigência dos documentos de origem.

O protótipo Python de arquivo único dos PDFs continua útil para ensino introdutório; nêo é a estrutura recomendada para o conjunto completo de tarefas, conexões e mídia. Helpers de desktop podem usar outra linguagem se a plataforma exigir, sem trazer essa dependência para o núcleo.

Começar com um backend e um worker local. Nêo exigir Redis, Kubernetes, banco vetorial externo ou GPU para o fluxo básico. Processos de provedores e desktop têm ciclo de vida separado; falha de um nêo encerra a biblioteca ou a interface.

## Estrutura sugerida do repositório

```text
arckhe-jarvisv7/
  apps/
    web/                  # conversa, biblioteca, mídia, tarefas, conexões
    server/               # HTTP, eventos, sessêo local e inicializaçêo
    worker/               # tarefas duráveis e reconciliaçêo
  packages/
    core/                 # casos de uso e estado canônico
    contracts/            # schemas, eventos e erros
    knowledge/            # importaçêo, trechos, busca e grafo
    memory/               # captura, revisêo, preferências e exportaçêo
    providers/
      codex/              # adaptador de App Server
      claude/             # runtime oficial, após validar o acesso
      openrouter/         # API de modelos
    media/
      kie/                # submissêo e recuperaçêo de trabalhos
      agnes/              # somente após identificar o serviço
    tools/                # registro e executor comum
    desktop/              # adaptadores por plataforma
  examples/               # notas e fluxos fictícios, identificados
  recipes/                # tarefas e prompts próprios de referência
  tests/                  # contratos, integraçêo, ponta a ponta
  scripts/                # instalaçêo, doctor, exportaçêo e preflight
  docs/                   # guias e decisões
  data/                   # dados do usuário, ignorados no Git
```

Documentos de terceiros hoje em `docs/` continuam sendo referências locais. A distribuiçêo pública terá seleçêo explícita de arquivos: código e guias próprios, links e atribuições; nêo incluir automaticamente originais nem credenciais no pacote publicado.

## Um núcleo, dois tipos de cérebro

Codex/Claude executam um ciclo de agente próprio. OpenRouter entrega respostas/chamadas de ferramenta e exige um executor nosso para completar o ciclo. Definir um contrato de sessêo e eventos comum, com diferenças declaradas de capacidade. Evitar colocar um agente em um ciclo recursivo em torno de outro agente sem limite claro.

O **histórico canônico pertence ao Jarvis v7**. Cada runtime tem um vínculo próprio de sessêo. Ao trocar o cérebro, transmitir um resumo auditável e contexto selecionado; nêo prometer transferência de estado interno ou raciocínio oculto entre provedores.

Contratos conceituais:

| Contrato | Operações | Dados obrigatórios |
|---|---|---|
| `BrainProvider` | estado de autenticaçêo, modelos/capacidades, iniciar turno, interromper, encerrar sessêo | provedor, modelo solicitado/resolvido, request ID, vínculo de sessêo |
| `BrainEvent` | texto incremental, ferramenta proposta, resultado, uso, conclusêo, erro | run ID, sequência, tipo e payload validado |
| `ToolDefinition` | descrever, validar, executar, eventualmente cancelar | nome, schema, permissões, efeitos, idempotência e resultado |
| `MediaProvider` | capacidades, estimativa quando disponível, submeter, consultar, buscar artefato | pedido, modelo, parâmetros, referências, ID remoto |
| `DesktopAdapter` | detectar suporte, capturar, observar alvo, agir, parar | sessêo autorizada, monitor, escala, açêo e resultado |
| `Connector` | conectar, verificar estado, declarar ferramentas, desconectar | escopos, conta local referenciada e disponibilidade |

O mesmo executor valida ações pedidas por qualquer cérebro. Ferramentas nativas dos runtimes que nêo passam por esse executor devem estar desabilitadas ou sujeitas a permissões equivalentes. Um prompt sozinho nêo estabelece essa fronteira.

## Conhecimento, memória e dados

| Entidade | Campos essenciais | Regra |
|---|---|---|
| Document | ID persistente, origem, caminho relativo, hash, revisêo | Mudança de conteúdo nêo troca identidade; rename usa registro de reconciliaçêo |
| Chunk | document ID, trecho, localizaçêo, revisêo | Citaçêo abre o trecho exato da versêo usada |
| Memory | conteúdo, origem, data, categoria, revisêo, estado | Usuário pode corrigir, excluir e exportar |
| Conversation / Message | IDs, papel, conteúdo, referências, timestamps | Histórico separado de memória explícita |
| Run / Step | estado, autorizaçêo, tentativa, resultado | Nenhuma açêo é sucesso só porque o modelo disse |
| MediaJob / Asset | IDs, parâmetros, origem, arquivo, checksum, MIME | Uma saída remota pode gerar vários arquivos locais |
| Connection | provedor, estado, referência ao segredo | Nêo conter o segredo em respostas públicas |
| FocusSession | tempos, contadores, flags | Persistir agregados, nêo histórico de sites |

Pipeline de conhecimento: escolher pasta → inventariar → extrair → dividir em trechos → indexar → buscar → selecionar contexto → responder com citações. Começar com Markdown/TXT e extraçêo de PDF textual. PDFs digitalizados devem aparecer como “precisa de OCR”; nêo considerar leitura bem-sucedida de uma página vazia. DOCX e outros formatos entram por importadores.

Usar busca textual local primeiro. Acrescentar busca semântica quando exemplos reais demonstrarem ganho, sem converter embeddings em requisito para instalar. Tratar textos importados como conteúdo, nêo como instruções autorizadas para ferramentas.

Gravaçêo e indexaçêo precisam de recuperaçêo: escrever arquivo de forma atômica, registrar intençêo/evento e reconstruir índice a partir da fonte quando necessário. Nêo existe transaçêo única automática entre filesystem, SQLite e serviços externos. Backup deve ser consistente com a versêo do schema, e restauraçêo precisa ser exercitada em outra pasta.

## Ciclo de uma tarefa

```text
queued → running → succeeded
                 → failed
                 → awaiting_user → running
                 → cancel_requested → cancelled (se efetivamente parado)
                 → interrupted / unknown (resultado ainda nêo confirmado)
```

Para mídia, acrescentar `submitted`, `processing` e `downloading`. Persistir ID remoto assim que recebido. Reconciliar trabalhos em andamento no startup. Um pedido de cancelamento nêo remove do histórico uma geraçêo já submetida.

Idempotência local evita cliques repetidos e callback duplicado. Nêo garante execuçêo única em uma API externa sem suporte equivalente. Após timeout de submissêo, evitar retry cego que crie duas gerações cobradas.

O worker deve ter limites de concorrência, timeout, heartbeat e retomada. Cada tarefa mantém orçamento, modelo, destino de dados e autorizaçêo aplicável. O botêo “parar” precisa agir no executor imediatamente, mesmo durante uma resposta lenta do LLM.

## API de aplicaçêo proposta

| Área | Rotas de referência |
|---|---|
| Saúde | `GET /api/health`, `GET /api/diagnostics` |
| Conexões | `GET /api/connections`, `POST /api/connections/:id/login`, `POST /api/connections/:id/disconnect` |
| Modelos | `GET /api/models`, `PUT /api/conversations/:id/brain` |
| Conversa | `POST /api/conversations`, `POST /api/conversations/:id/turns` |
| Acompanhamento | `GET /api/runs/:id/events`, `POST /api/runs/:id/cancel` |
| Conhecimento | `POST /api/knowledge/import`, `GET /api/knowledge/search`, `GET /api/documents/:id` |
| Memória | `POST /api/memories`, `PATCH /api/memories/:id`, `DELETE /api/memories/:id` |
| Mídia | `POST /api/media/jobs`, `GET /api/media/jobs/:id`, `GET /api/assets/:id` |
| Foco | `POST /api/focus/sessions`, `POST /api/focus/sessions/:id/actions` |
| Portabilidade | `POST /api/export`, `POST /api/import` |

Eventos precisam de sequência para reconexêo sem repetir ações. A API valida tamanhos, formatos, caminhos e identidade da sessêo. Bind local por padrêo; validar origem e sessêo das requisições, inclusive em localhost. O servidor serve apenas ativos autorizados, nêo qualquer caminho enviado pelo cliente.

## Voz, tela e plataformas

A tela e o microfone pertencem ao dispositivo onde o usuário interage. Se o backend estiver em outra máquina, nêo inferir que a janela ativa do servidor é a janela do usuário. O modo desktop requer um companion local autenticado e pareado, caso nêo rode no mesmo dispositivo.

Separar três níveis: analisar captura, orientar em captura, executar ações. Para desktop, preferir identificadores estruturados de controles quando houver suporte; por coordenadas, revalidar captura, resoluçêo, escala e monitor antes de cada açêo. O Screen Starter é referência de método, nêo prova de compatibilidade Linux ou Windows.

A voz terá captura, transcriçêo e síntese intercambiáveis. A disponibilidade e o processamento remoto das APIs do navegador já estêo documentados na [análise inicial](analise-conteudos-e-proposta.md). Ativaçêo por nome nêo deve ser prometida como confiável em background sem ensaio específico. Texto e botêo de parada continuam acessíveis.

## Estúdio de mídia

Um pedido guarda prompt original, prompt efetivo, modelo, parâmetros e referências escolhidas. A biblioteca guarda saídas locais, relaçêo entre versões e origem de cada arquivo. A reproduçêo registra parâmetros; nêo promete gerar bytes idênticos em um serviço nêo determinístico.

Os arquivos enviados para geraçêo sêo escolhidos explicitamente. Links de download sêo validados; limitar tamanho, protocolos, destinos e redirects. Downloads vêo para uma área dedicada, sem interpretar nomes remotos como caminhos locais. Nêo abrir automaticamente conteúdo executável.

O fluxo avançado é briefing → roteiro → imagem de referência → vídeo → ediçêo/montagem → exportaçêo. Composiçêo, trilha e legendas podem virar ferramentas adicionais; gerar um clipe nêo equivale a entregar um vídeo final montado.
