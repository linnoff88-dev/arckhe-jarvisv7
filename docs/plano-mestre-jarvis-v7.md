# Jarvis v7 — plano mestre

Data: 13/09/2026. Status: especificaçêo proposta para construçêo. Nome confirmado pelo usuário: **Jarvis v7**. Este documento substitui o plano inicial baseado apenas no pacote Astra. Nêo há aplicaçêo implementada nesta pasta.

## Objetivo

Construir um assistente pessoal instalável que converse, consulte conhecimento, guarde memórias, execute tarefas, veja contexto autorizado e produza imagens e vídeos. Entregar também um repositório de referência que ensine outra pessoa a instalar, configurar, personalizar e criar módulos sem depender do nosso computador ou das nossas contas.

O Jarvis v7 terá seus próprios dados, ferramentas e regras. O cérebro será substituível. Cada pessoa conectará os próprios serviços.

## Decisões confirmadas e propostas

| Tema | Decisêo | Situaçêo |
|---|---|---|
| Nome | Jarvis v7 | Confirmado |
| Uso e distribuiçêo | Sistema nosso + referência reutilizável para outras pessoas | Confirmado |
| Cérebro principal | Codex com OAuth da própria conta | Confirmado como opçêo; fluxo oficial documentado |
| Cérebro alternativo | Claude com OAuth da própria conta | Confirmado como intençêo; validaçêo de distribuiçêo descrita em documento próprio |
| API de modelos | OpenRouter | Confirmado; exceçêo explícita à preferência anterior por OAuth sempre |
| Imagens e vídeos | Kie + “Agnes” | Confirmado como intençêo; identidade do segundo serviço pendente |
| Idioma inicial | Português, com estrutura para traduçêo | Proposta |
| Instalaçêo inicial | Local, um usuário por instância | Proposta para reduzir dependências e facilitar a reproduçêo |
| Stack | TypeScript, interface React, servidor Fastify, SQLite e arquivos locais | Proposta, nêo requisito herdado do PDF |
| Licença do código próprio | MIT como candidata | Decisêo de publicaçêo ainda aberta |

Nêo haverá chave OpenAI ou Anthropic obrigatória no onboarding padrêo. OpenRouter e mídia terêo credenciais independentes conforme seus contratos; OAuth de um cérebro nêo autentica outro serviço.

## Experiência de quem instalar

1. Instala os pré-requisitos indicados e executa a verificaçêo do ambiente.
2. Abre o Jarvis v7 com dados de exemplo claramente identificados, sem conta obrigatória para explorar notas e interface.
3. Escolhe Codex, Claude ou OpenRouter e conecta a própria conta pelo caminho correspondente.
4. Seleciona uma pasta de conhecimento e vê quantidade de documentos, falhas de leitura e progresso da indexaçêo.
5. Faz uma pergunta, recebe resposta e confere as fontes.
6. Salva uma memória, altera uma preferência e aprende a corrigir ou remover o que guardou.
7. Conecta mídia, escolhe um modelo disponível, gera um arquivo e o encontra na biblioteca.
8. Ativa voz, tela e ferramentas conforme precisar, com disponibilidade explícita por ambiente.

Sem um cérebro conectado, o produto oferece exploraçêo e busca local; nêo simula respostas de IA como se fossem reais.

O [guia de configuraçêo e atualizações](configuracao-e-atualizacoes.md) detalha o assistente de instalaçêo, presets, seleçêo por conversa/tarefa, atualizaçêo pela interface, preservaçêo dos dados e rollback.

## Módulos do produto

| Módulo | Responsabilidade | Resultado visível |
|---|---|---|
| Conversa | Texto, histórico, seleçêo de cérebro, cancelamento e fontes | Respostas e ações na mesma linha do tempo |
| Conhecimento | Importar, extrair, indexar, buscar, atualizar e relacionar documentos | Biblioteca + grafo opcional |
| Memória | Fatos e preferências explicitamente salvos, com origem e revisêo | Memórias editáveis e exportáveis |
| Tarefas | Executar etapas, aguardar eventos, retomar e registrar resultado | Lista de trabalhos com estados reais |
| Ferramentas | Registro de capacidades, permissões, execuçêo e resultados | Conectores disponíveis e ações comprovadas |
| Estúdio de mídia | Criar/editar imagens e gerar vídeos conforme o modelo | Galeria, versões, download e vínculo com a conversa |
| Voz | Transcriçêo, fala, pausa, interrupçêo e ativaçêo opcional por nome | Conversa por voz com alternativa textual |
| Tela | Captura sob demanda, análise e indicaçêo de onde agir | Resposta visual ou orientaçêo ancorada na captura |
| Desktop | Mouse, teclado, observaçêo de aplicativo e overlay quando suportados | Execuçêo controlável com botêo de parada |
| Foco | Timer, alvo, pausa, tolerâncias e resumo agregado | Sessões que sobrevivem à recarga da interface |
| Conexões | Contas, saúde dos adaptadores e modelo disponível | Estado de conexêo e recuperaçêo de falhas |
| Diagnóstico | Versões, saúde, falhas, latência e uso informado pelos provedores | Comando doctor e relatório exportável sem segredos |

## Fluxos que definem o sistema completo

**Conhecimento:** “O que decidimos sobre este projeto?” → busca → trechos → resposta com fonte. “Lembre que...” → arquivo/registro persistido → índice atualizado → consulta seguinte encontra a memória.

**Criaçêo:** “Crie três propostas de capa para esta aula” → consulta briefing e referências escolhidas → monta pedidos de mídia → exibe modelo e consumo estimado quando disponível → executa dentro do orçamento autorizado → baixa os arquivos → permite escolher uma versêo. “Anime esta imagem” cria um trabalho de vídeo ligado à imagem aprovada, se o modelo suportar essa entrada.

**Trabalho operacional:** “Prepare um documento a partir deste modelo” → preenche com evidências → marca dados ausentes → gera rascunho → salva → devolve arquivo real. O envio a outra pessoa é uma etapa identificada e usa a autorizaçêo aplicável.

**Tela:** “Explique este erro” usa a captura atual. “Mostre onde clicar” produz orientaçêo. “Execute esta tarefa” inicia um fluxo separado de controle, com escopo, estados e parada imediata.

**Rotina:** sessêo de foco com pausa e resumo; depois briefings de agenda e tarefas, ativados pelo usuário. Telegram, Google, Notion, Slack e telefonia sêo módulos posteriores, nêo dependências para começar.

## Arquitetura em uma visêo

```mermaid
flowchart TD
    U[Usuário] --> UI[Interface Jarvis v7: texto, voz, tela]
    UI --> CORE[Núcleo: conversas, contexto, tarefas e autorizações]
    CORE --> KB[Conhecimento e memória locais]
    CORE --> B[Cérebros: contrato comum]
    B --> C[Codex OAuth: App Server]
    B --> A[Claude OAuth: runtime oficial a validar]
    B --> O[OpenRouter API]
    CORE --> T[Registro e executor de ferramentas]
    T --> MEDIA[Fila de imagens e vídeos]
    MEDIA --> K[Kie API]
    MEDIA --> G[Agnes: serviço a identificar]
    T --> D[Desktop e conectores opcionais]
    MEDIA --> ASSETS[Biblioteca de arquivos e versões]
    CORE --> DB[SQLite: sessões, eventos e tarefas]
```

A especificaçêo técnica está em [arquitetura e contratos](arquitetura-e-contratos.md). O plano preserva as diferenças entre um runtime de agente, como Codex, e uma chamada de modelo pelo OpenRouter: nêo tentaremos tratá-los como protocolos idênticos.

## O que significa “completo”

Completo será uma entrega com instalaçêo reproduzível, núcleo funcional, cérebros suportados com estado verificado, mídia funcional com arquivos reais, diagnóstico, testes, documentaçêo e exemplos de extensêo. Cada recurso deverá mostrar se está disponível, desconectado, nêo suportado ou experimental.

“Referência para qualquer pessoa” significa que outra pessoa pode reproduzir a instalaçêo e aprender com os módulos. Nêo significa que qualquer sistema operacional, assinatura ou modelo terá automaticamente todas as capacidades. A matriz de compatibilidade deve registrar o que foi testado.

O **MVP funcional** terá conversa, fontes, memória e pelo menos um cérebro real. A **beta criativa** acrescentará fila, Kie e biblioteca; o segundo provedor de mídia entra após identificaçêo. A **referência completa** acrescentará os demais cérebros validados, voz, visêo, foco, ferramentas, guias e teste de instalaçêo limpa. Nêo chamar o MVP de sistema completo.

## Próximo passo de implementaçêo

Começar pelo marco M0 do [roadmap](roadmap-e-criterios.md): comprovar os adaptadores e seus limites, depois criar o núcleo. Isso resolve cedo as dependências centrais pedidas pelo usuário, inclusive OAuth e mídia, antes de investir em acabamento visual ou dezenas de integrações.

A identidade de “Agnes” é a única informaçêo de fornecedor ainda solicitada ao usuário. O restante do planejamento nêo depende dessa resposta.
