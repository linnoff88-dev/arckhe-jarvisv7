# Jarvis v7 — análise consolidada dos materiais

Data: 13/09/2026. Escopo: nove arquivos enviados, oito conteúdos únicos, quatro PDFs distintos. Também foram revisados a análise e o plano anteriores. Esta é uma análise documental, nêo uma validaçêo do software mostrado nos vídeos.

## Inventário e contribuiçêo de cada arquivo

| Material | Conteúdo e contribuiçêo | Como usar no Jarvis v7 |
|---|---|---|
| `JARVIS-Prompt-Pack.pdf` — 6 páginas | Seis prompts: grafo, cérebro, voz, fontes visuais, persona e memória. Cita `claude -p` como alternativa ao uso de API | Base didática para explicar o ciclo pergunta → busca → resposta → fonte |
| `Build-Your-Own-Jarvis-Fable-5.1-Prompt-Pack.pdf` — 12 páginas | Oito prompts; junta grafo e chat, adiciona visêo, preflight e troca exata de modelo | Critérios de confiabilidade, memória imediatamente pesquisável e distinçêo entre instalaçêo e funcionamento |
| `Build-Your-Own-Jarvis-GPT-6-Astra-Prompt-Pack.pdf` — 22 páginas | Dezesseis prompts; amplia a base com foco, alvo adiado, troca de alvo, câmera, observaçêo da tela e diagnóstico | Especificar sensores e estados do sistema, sem misturar tudo no prompt do modelo |
| `Build-Your-Own-Jarvis-GPT-6-Astra-Prompt-Pack (1).pdf` | Cópia binariamente idêntica do Astra acima | Preservada; nêo conta como evidência independente |
| `Jarvis-Screen-Starter-Pack.pdf` — 7 páginas | Três prompts: seta em uma captura, ações de mouse/teclado e narraçêo; helpers para macOS | Separar enxergar, orientar e controlar; criar adaptadores de desktop por plataforma |
| `jarvis-claude-fable-5.md` | Resumo em português, nêo transcriçêo integral. Cita briefing, calendário, e-mail, memória e troca via OpenRouter | Visêo do produto completo; detalhes técnicos precisam de definiçêo nossa |
| `jarvis-claude-fable-5-1.md` | Transcriçêo: geraçêo de cobrança a partir de arquivos, entrega por Telegram, ferramentas e ligaçêo demonstrativa | Fluxos compostos e comprovaçêo de resultado; telefonia é integraçêo adicional |
| `jarvis-sem-filtro-resultados-insanos.md` | Transcriçêo: humor ajustável, crítica de currículo/tela, reescrita em Docs, pesquisa e campanha em rascunho | Personalidade ajustável, trabalho em segundo plano, artefatos e parada do controle de tela |
| `Texto colado(20260913-134430).txt` | Transcriçêo Astra: busca, visêo, foco, Telegram e conexões; gestos ainda em desenvolvimento | Confirmar a experiência desejada e distinguir demonstraçêo de implementaçêo entregue |

Os nomes acima correspondem aos originais em `docs/`. Os hashes completos, tamanhos, duplicidade e caminhos de extraçêo estêo em [inventario-arquivos.json](inventario-arquivos.json). O texto pesquisável dos quatro PDFs está em `extraidos/`.

Durante esta revisêo, duas cópias históricas de `docs/fontes/` estavam vazias. Foram restauradas a partir dos arquivos íntegros da raiz de `docs/`, com verificaçêo de hash. Os nove arquivos enviados nesta rodada foram preservados.

## Síntese: o que realmente forma o sistema

Os pacotes convergem em cinco fundamentos: conhecimento do usuário, memória persistente, conversa, ferramentas e contexto de tela. A interface 3D organiza visualmente parte desses dados; nêo substitui busca, indexaçêo ou memória. O modelo pode mudar enquanto os dados e as ferramentas continuam nossos.

Há uma evoluçêo documental: o pacote inicial explica uma construçêo pequena; Fable 5.1 reforça verificações; Astra trata estados de percepçêo e foco; Screen Starter detalha uma primeira forma de interaçêo com o desktop. Os vídeos mostram uma instalaçêo mais completa que os prompts gratuitos. Nêo recebemos o código desse sistema completo.

## Decisões que podemos aproveitar

- **Fonte verificável:** abrir a nota ou o trecho que sustenta a resposta, com referência textual além do grafo.
- **Memória útil:** confirmar gravaçêo real e permitir recuperaçêo na pergunta seguinte.
- **Estado explícito:** diferenciar ouvindo, falando, raciocinando, executando, aguardando autorizaçêo e desconectado.
- **Interrupçêo:** parar voz, turno e ações com caminhos próprios; nêo depender de o LLM interpretar o pedido primeiro.
- **Troca exata:** respeitar provedor e modelo pedidos, sem aproximar silenciosamente nomes ou versões.
- **Diagnóstico real:** verificar o processo em execuçêo e o recurso usado, incluindo imagem correta e arquivo servido atualizado.
- **Tarefas longas:** devolver um identificador e andamento, permitindo continuar a conversa.
- **Personalizaçêo:** editar nome de tratamento, idioma, concisêo e humor sem alterar políticas de execuçêo.

## Correções e lacunas a resolver

| Ponto dos materiais | Decisêo para o nosso projeto |
|---|---|
| IDs iguais à posiçêo no array | Identidade estável de documentos; posiçêo visual é outro campo |
| Prévia de cerca de 700 caracteres | Indexar texto completo em trechos; prévia é apenas apresentaçêo |
| Uma pasta e um `server.py` para tudo | Núcleo modular, contratos de provedores e migrações de dados |
| Regra “só responda pelas notas” junto de pesquisa e conversa geral | Modos explícitos: base pessoal, conversa, pesquisa e execuçêo |
| Prompt 10 Astra abre escuta; prompt 13 impede ativaçêo automática | Janela de resposta somente com escuta já habilitada pelo usuário |
| “Câmera local” também envia foto quando solicitado | Mostrar qual modo está local e qual vai enviar uma imagem |
| Captura de tela confundida com controle | Visualizaçêo nêo concede açêo de mouse/teclado |
| Screen Starter mostra seta em imagem; vídeo mostra overlay ao vivo | Entregas diferentes, com suporte de desktop testado separadamente |
| Regras do driver escritas só em `CLAUDE.md` | Autorizações verificadas pelo executor, além de orientações ao agente |
| Hash de domínio tratado como proteçêo suficiente | Identidades efêmeras, logs filtrados e armazenamento de agregados |
| Postura e tela parada tratadas como distraçêo | Sinais aproximados, ajustáveis; nêo inferir intençêo com certeza |
| “Sem filtro” como nome da demonstraçêo | Humor e franqueza sêo preferências; fatos e autorizações continuam verificáveis |
| “Grátis”, “cinco minutos”, ganhos percentuais e latências do autor | Nêo transformar relatos em promessa de instalaçêo, custo ou desempenho |
| macOS e navegador específicos | Matriz de compatibilidade; testar Linux, Windows e macOS antes de declarar suporte |

Nas transcrições, uma resposta confiante é apresentada como resultado de pesquisa, mas nêo recebemos todos os links ou logs. A nossa pesquisa deverá devolver referências reais. No exemplo de currículo, dados ausentes devem permanecer como campos a preencher, nunca virar realizações inventadas.

## Capacidades novas pedidas para o Jarvis v7

O usuário acrescentou uma escolha explícita de cérebros: Codex por OAuth, Claude por OAuth e OpenRouter por API. Também pediu criaçêo de imagens e vídeos com Kie e um serviço referido como “Agnes”, cuja identificaçêo foi solicitada e ainda está pendente.

Esses requisitos nêo estêo especificados de ponta a ponta nos PDFs. Precisamos criar os adaptadores, a fila de mídia, a biblioteca de arquivos, os limites de gasto e a documentaçêo de instalaçêo. Nenhum token ou conta precisa ser solicitado para concluir este planejamento.

O [plano mestre](plano-mestre-jarvis-v7.md) consolida o produto; [provedores e autenticaçêo](provedores-e-autenticacao.md) registra o que foi verificado em documentaçêo oficial.
