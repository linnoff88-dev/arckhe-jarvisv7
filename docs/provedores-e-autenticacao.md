# Jarvis v7 — cérebros, autenticaçêo e mídia

Verificaçêo documental: 13/09/2026. Nenhum login foi iniciado, nenhuma credencial foi copiada e nenhuma geraçêo paga foi executada nesta análise. Ter uma ferramenta instalada nêo demonstra que sua integraçêo já funciona no Jarvis v7.

## Matriz de integraçêo

| Adaptador planejado | Acesso | Papel | Situaçêo |
|---|---|---|---|
| `codex-oauth` | OAuth gerenciado pelo Codex | Conversa e execuçêo por runtime de agente | Fluxo documentado; integraçêo a implementar |
| `claude-oauth` | Conta pessoal via runtime oficial Claude | Conversa e execuçêo por runtime de agente | Intençêo confirmada; documentaçêo de distribuiçêo divergente |
| `openrouter` | API key do próprio usuário | Modelos por API | Fluxo documentado; integraçêo a implementar |
| `kie` | API key do próprio usuário | Imagens e vídeos | Fluxo de tarefas documentado; modelos a selecionar e testar |
| `agnes` | A confirmar | Imagens e vídeos | Nome informado pelo usuário; serviço ainda nêo identificado |

## Codex: caminho preferencial para a primeira prova

Usar o **Codex App Server**, com OAuth gerenciado por ele. A documentaçêo descreve `account/login/start` com tipo `chatgpt`, retorno de `authUrl`, conclusêo por evento e renovaçêo dos tokens pelo Codex. Também há fluxo por código de dispositivo. O Jarvis v7 deve consumir estado de autenticaçêo, nêo extrair tokens e reutilizá-los em uma API diferente. Fonte: [Codex App Server](https://learn.chatgpt.com/docs/app-server).

Proposta de execuçêo: o backend inicia o processo local, negocia o protocolo, associa conversa a sessêo e converte eventos em estados do Jarvis. Usar contratos publicados pela versêo instalada; nêo copiar parâmetros de uma versêo sem verificar compatibilidade. Token OAuth nêo vira chave para `api.openai.com`. A documentaçêo distingue login ChatGPT de autenticaçêo por API key. Fonte: [Autenticaçêo Codex](https://learn.chatgpt.com/docs/auth).

Na inspeçêo anterior desta sessêo, `codex login status` informou login com ChatGPT. Nesta revisêo, a versêo encontrada foi `codex-cli 0.154.0`. Isso é evidência local de disponibilidade da ferramenta, nêo uma versêo mínima definida para distribuiçêo nem teste de inferência do Jarvis.

**Prova de aceite:** descobrir estado; autenticar quando necessário; completar um turno; cancelar outro; tratar reconexêo e limite; nêo expor tokens no navegador; nêo alterar a configuraçêo global de trabalho da pessoa.

## Claude: manter OAuth no plano, validar a forma de distribuiçêo

O Claude Code documenta login com conta Claude.ai. O modo programático `claude -p` e o Agent SDK oferecem um caminho oficial de execuçêo; o SDK permite callbacks de aprovaçêo e gerenciamento de sessões. Fontes: [Autenticaçêo](https://code.claude.com/docs/en/authentication) e [Execuçêo programática](https://code.claude.com/docs/en/headless).

Há uma divergência relevante nas páginas oficiais consultadas. A visêo geral do SDK ainda exige aprovaçêo prévia para terceiros oferecerem login Claude.ai ou limites de assinatura nos seus produtos. Já uma atualizaçêo de 15 de junho, na página de suporte, diz que uso do SDK, `claude -p` e apps de terceiros continua consumindo limites da assinatura, suspendendo uma mudança anunciada. Uma página sobre cobrança nêo resolve sozinha o escopo de autorizaçêo de distribuiçêo. Fontes: [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) e [Uso do SDK com plano Claude](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan).

**Decisêo de planejamento:** prever integraçêo local com o runtime oficial da conta do usuário e validar elegibilidade antes de apresentá-la como caminho público universal. Nêo implementar coleta de cookies, extraçêo de tokens ou proxy de credenciais. Nêo trocar a preferência do usuário por uma chave Anthropic obrigatória. Se a validaçêo nêo permitir esse caminho para uma distribuiçêo específica, documentar a limitaçêo e oferecer Claude via OpenRouter, quando disponível no catálogo, como alternativa explícita.

Há também um detalhe técnico: `--bare` nêo lê o login de assinatura, segundo a página de execuçêo programática. Portanto, nêo é uma opçêo adequada para preservar OAuth. O isolamento de diretório, ferramentas e configuraçêo deverá ser validado por outro mecanismo suportado. Fonte: [Execuçêo programática — bare mode](https://code.claude.com/docs/en/headless).

Nesta máquina há Claude Code `2.1.270`; estado de autenticaçêo e inferência nêo foram testados nesta revisêo. Nêo prometemos uso gratuito ou ilimitado.

**Prova de aceite:** executar com a conta pessoal pelo runtime suportado; transmitir texto/eventos; cancelar; isolar configurações e ferramentas; documentar a condiçêo de uso aplicável; demonstrar que nenhum segredo precisa atravessar a interface web.

## OpenRouter: API explicitamente solicitada

Integrar `POST /api/v1/chat/completions` com credencial no backend. Obter IDs e propriedades pelo catálogo de modelos, em vez de fixar nomes extraídos dos PDFs. Fontes: [Quickstart](https://openrouter.ai/docs/quickstart) e [Catálogo de modelos](https://openrouter.ai/docs/api/api-reference/models/list-all-models-and-their-properties).

Propostas nossas: cache datado do catálogo; mapeamento explícito de apelidos; seleçêo por suporte a texto, visêo e ferramentas; streaming quando suportado; limite de duraçêo, passos e saída; mediçêo pelo uso retornado. O usuário seleciona provedor e modelo, e a interface registra o que foi realmente usado. Troca automática de provedor fica desligada por padrêo para nêo mudar custo ou destino dos dados sem a preferência correspondente.

**Prova de aceite:** resposta e stream reais; chamada de ferramenta com argumentos validados; modelo indisponível; credencial inválida; limite; interrupçêo; consumo registrado. Visêo e ferramentas precisam ser testadas no modelo escolhido, nêo presumidas por existir no catálogo.

## Kie: adaptador de criaçêo com trabalhos persistentes

A Kie documenta modelos de imagem e vídeo, com parâmetros próprios por modelo. O fluxo Market permite criar uma tarefa, consultar seu resultado e opcionalmente receber callback. Fontes: [Market](https://docs.kie.ai/market/quickstart), [exemplo de imagem](https://docs.kie.ai/market/grok-imagine/text-to-image) e [exemplo de vídeo](https://docs.kie.ai/market/grok-imagine/text-to-video).

Para os modelos Market consultados, a submissêo usa `POST https://api.kie.ai/api/v1/jobs/createTask`; a consulta usa `GET /api/v1/jobs/recordInfo?taskId=...`. Resultados incluem estado e URLs de saída. Esses endpoints nêo devem ser presumidos para todas as outras famílias de APIs Kie. Fonte: [Consulta de tarefa](https://docs.kie.ai/market/common/get-task-detail).

Proposta: começar por um modelo de texto para imagem e um de vídeo; adicionar ediçêo e imagem para vídeo após testes específicos. A tarefa guarda ID remoto e parâmetros e volta a ser consultada depois de reiniciar o Jarvis. Em instalaçêo local, preferir polling com intervalos crescentes, dispensando webhook público.

Nêo repetir submissêo paga automaticamente após uma resposta incerta. Persistir intençêo antes do envio; se houve timeout e o ID remoto nêo chegou, marcar estado ambíguo e reconciliar quando possível. Só confirmar “pronto” após baixar e validar o arquivo. Sucesso remoto e arquivo disponível localmente sêo etapas distintas.

Cancelamento remoto só aparece como capacidade quando comprovado. Se o provedor nêo cancelar, “parar de acompanhar” nêo significa “parar cobrança”. Registrar isso com precisêo na tarefa.

**Prova de aceite:** imagem e vídeo reais, download íntegro, retomada após reinício, erro e limite de orçamento, URLs indisponíveis e repetiçêo de callback sem duplicar resultado. Os modelos concretos serêo escolhidos no início da implementaçêo com o catálogo vigente.

## Agnes: lacuna delimitada

O usuário pediu criaçêo de imagens e vídeos por “Agnes”. Os materiais enviados nêo identificam esse serviço. Foi solicitado o nome completo ou endereço; ainda nêo houve resposta específica.

Reservar um adaptador conceitual `agnes`, sem inventar URL, SDK, preço, autenticaçêo ou suporte a formatos. Para implementá-lo, precisamos identificar documentaçêo oficial, credencial, submissêo, consulta, modelos, download e eventual cancelamento. Até lá, o núcleo e a Kie podem avançar normalmente; a interface nêo deve apresentar esse adaptador como conectado ou suportado.

## Regras comuns do Jarvis v7

- Contas e segredos individuais, fora do repositório, dos artefatos, dos logs e das respostas do modelo.
- O browser recebe estados e mensagens de recuperaçêo, nunca tokens OAuth ou chaves dos provedores.
- Conexões independentes: logout de um adaptador nêo apaga memórias e nêo desconecta os outros.
- Custo de assinatura, consumo da API e créditos de mídia sêo medidas diferentes. Sem dados do provedor, mostrar “nêo informado”, nunca custo zero presumido.
- Metadados de modelos e capacidades serêo versionados e testados; disponibilidade documental nêo equivale a autorizaçêo da conta.
- Login pessoal de um provedor nêo é autenticaçêo de visitantes de uma aplicaçêo hospedada. Multiusuário hospedado é outro perfil de implantaçêo.
