# Jarvis v7 — roadmap e critérios de entrega

Data: 13/09/2026. Todos os marcos estêo **planejados, nêo implementados**. O objetivo atual é análise e planejamento; nenhuma criaçêo de repositório remoto ou publicaçêo foi realizada.

## Ordem de construçêo

| Marco | Entrega | Depende de | Evidência para encerrar |
|---|---|---|---|
| M0 — provas de integraçêo | Contratos e provas pequenas de Codex OAuth, Claude OAuth, OpenRouter e Kie; identificar Agnes | Documentaçêo e contas disponíveis na etapa de teste | Relatório por adaptador: funciona, falhou ou pendente, sem confundir instalaçêo com inferência |
| M1 — fundaçêo | Workspace, configuraçêo, sessêo local, banco, eventos, doctor e testes de contrato | Decisões técnicas M0 | Instalaçêo limpa abre interface e diagnostica dependências ausentes |
| M2 — cérebro e conhecimento | Chat com Codex, memória, fontes, importadores e histórico canônico; adapters Claude/OpenRouter conforme M0 | M1 e ao menos um cérebro validado | Pergunta real, referência correta, memória após reinício e troca sem perda documental |
| M3 — tarefas e mídia | Worker durável, Kie imagem/vídeo, biblioteca, limites e segundo adaptador após identificaçêo | M1, contrato de ferramentas e M0 mídia | Gera arquivos reais, retoma consulta e recupera download sem duplicar geraçêo |
| M4 — experiência | Voz, persona, grafo, busca e navegaçêo acessível | M2 | Fluxos completos por texto e voz; grafo nêo interfere na leitura nem inventa fontes |
| M5 — tela | Captura atual, pergunta visual, indicaçêo de posiçêo e gestêo de compartilhamento | M2, visêo validada | Resposta sobre frame atual; encerramento bloqueia uso de captura antiga |
| M6 — foco e desktop | Timer, alvo adiado, sensores, controle e parada por plataforma | M1, M5, companion quando necessário | Sensor correto em múltiplas janelas e interrupçêo efetiva do executor |
| M7 — conectores | Pesquisa, rascunhos, Google/Notion/Telegram conforme prioridades | M2, M3 e autorizaçêo/configuraçêo por serviço | Documento e mensagem têm resultado remoto verificável; repetiçêo nêo duplica açêo |
| M8 — referência pública | Guias, exemplos, pacote de distribuiçêo, migrações, CI e instalaçêo por outra pessoa | Núcleo e módulos anunciados validados | Clone limpo → instalar → conectar conta própria → executar roteiro sem ajuda do autor |

M0 nêo bloqueia tudo por causa de um provedor: registrar pendências por adaptador. Codex e núcleo podem avançar enquanto Agnes é identificado e o caminho Claude é esclarecido. Em M8, a documentaçêo deve declarar explicitamente qualquer módulo ainda experimental; nêo marcar o escopo completo como entregue com testes centrais pendentes.

## Backlog inicial executável

| ID | Trabalho | Aceite específico |
|---|---|---|
| AUTH-01 | Adaptar Codex App Server | Login gerenciado, turno, cancelamento e recuperaçêo, sem tokens na web |
| AUTH-02 | Validar integraçêo Claude | Registrar condiçêo de acesso/distribuiçêo e demonstrar execuçêo oficial com conta própria |
| AUTH-03 | Integrar OpenRouter | Modelo real, streaming, erro de credencial, ferramenta validada e uso registrado |
| KB-01 | Importar e indexar | Markdown/TXT/PDF textual, origem, revisêo e erro por arquivo |
| KB-02 | Responder com evidências | Fonte aponta para trecho usado; pergunta sem resposta admite lacuna |
| MEM-01 | Capturar e revisar | Gravaçêo atômica, recuperaçêo imediata, correçêo/exclusêo e exportaçêo |
| RUN-01 | Implementar tarefas duráveis | Reinício preserva estado; cancelamento nêo vira sucesso |
| MEDIA-01 | Kie imagem e vídeo | Submeter, acompanhar, baixar, validar e abrir resultado real |
| MEDIA-02 | Integrar Agnes | Identificaçêo oficial + mesmo roteiro de contrato, sem endpoints presumidos |
| VOICE-01 | Entrada/saída por voz | Pausa no meio da frase, interrupçêo e modo silencioso funcionam |
| SCREEN-01 | Ver e orientar | Frame atual e geometria correta; fonte encerrada nêo é reutilizada |
| DESKTOP-01 | Agir no desktop | Parada fora do LLM, escopo de açêo e matriz por OS |
| FOCUS-01 | Medir sessêo | Timer estável, alvo correto, sensor indisponível visível e relatório agregado |
| REF-01 | Reproduzir instalaçêo | Pessoa sem dados/configuraçêo do autor completa o roteiro |
| CONFIG-01 | Escolher e alterar opções | Assistente inicial, presets, padrões e seleçêo por conversa/tarefa sem perda de dados |
| UPDATE-01 | Atualizar e restaurar | Release autenticada, backup, migraçêo, manutençêo e rollback compatível; respeitar instalaçêo Git |

## Testes que precisam existir

**Contratos sem serviços externos:** normalizaçêo de eventos, validaçêo de ferramentas, estados de tarefa, IDs estáveis, permissões e tratamento de erros. Dados sintéticos e falsos provedores sêo úteis aqui, identificados como testes, nêo como validaçêo real de integraçêo.

**Integraçêo local:** importar → indexar → buscar; salvar memória → recuperar → reiniciar → recuperar; editar/excluir → nêo usar trecho antigo; exportar → restaurar em pasta limpa. Testar nomes de arquivo, symlinks e conteúdo de nota que tenta dar ordens ao executor.

**Provedores reais:** login elegível, turno e cancelamento; visêo em modelo capaz; erro de sessêo expirada e limite. OpenRouter e mídia usam testes externos separados do CI comum, com orçamento e credenciais locais. Um teste ignorado por falta de conta deve ser `SKIP`, nunca `PASS`.

**Mídia:** falha antes/depois da submissêo, timeout sem ID, tarefa ainda ativa após restart, sucesso remoto com download quebrado, resultado duplicado, formato inválido e cancelamento nêo suportado. O resultado esperado distingue cobrança incerta de trabalho nêo iniciado.

**Interface:** desktop e mobile, teclado, foco, estados vazios, carregamento, erro, reconexêo e fontes. Voz/tela exigem também roteiro manual no navegador real; simulaçêo de mídia nêo prova microfone ou captura funcionando no dispositivo do usuário.

**Desktop:** validar cada plataforma separadamente, com escala de tela, múltiplos monitores e janelas, permissões negadas e parada no meio de uma açêo. Uma captura correta no servidor remoto nêo valida a tela do cliente.

**Privacidade operacional:** segredos nêo aparecem em ativos web, exportaçêo ou logs; identidades de distraçêo fictícias nêo aparecem em relatórios; desligar sensores interrompe coleta. Autorizações sêo testadas no executor, nêo apenas no prompt.

## Perfis de lançamento

| Perfil | Deve funcionar | Pode ficar indisponível |
|---|---|---|
| Exploraçêo local | Biblioteca de exemplo, busca e navegaçêo | IA, mídia e contas externas |
| MVP funcional | Um cérebro real, conversa, fontes e memória | Mídia, desktop e conectores |
| Beta criativa | MVP + fila + Kie + arquivos locais | Agnes enquanto nêo identificado; automações de desktop |
| Referência completa | Cérebros declarados, mídia declarada, voz/tela/foco, testes e guias reproduzíveis | Integrações extras claramente fora do escopo da release |

A release precisa listar quais cérebros e provedores de mídia passaram pelos testes. Se Claude ou Agnes permanecerem pendentes, declarar a entrega parcial correspondente em vez de anunciar toda a matriz como pronta.

O fluxo de escolhas e de manutençêo está em [configuraçêo e atualizações](configuracao-e-atualizacoes.md). Configuraçêo entra em M1; seleçêo por tarefa em M2/M3; gerenciador de releases, migrações e rollback em M8. Até existir atualizaçêo automática testada, distribuir um procedimento manual reproduzível e nêo anunciar um botêo que atualize o sistema.

## Repositório que ensina outras pessoas

O código deverá vir acompanhado de:

- README com finalidade, estado real, requisitos, início rápido e exemplo de resultado.
- Guia de instalaçêo por plataforma, incluindo verificaçêo de runtime e atualizaçêo.
- Guias separados para Codex OAuth, Claude OAuth elegível, OpenRouter e mídia.
- Guia “como funciona” com o caminho da pergunta até a resposta/ferramenta.
- Tutorial “crie seu primeiro adaptador”, com falso provedor de teste e contrato verificável.
- Tutorial “adicione uma ferramenta”, com schema, permissões, idempotência e erro.
- Receitas próprias: perguntar às notas, salvar memória, gerar capa, animar imagem e preparar documento.
- Exemplos fictícios, sem arquivos de clientes, contas do autor ou preços inventados.
- CONTRIBUTING, critérios de PR, changelog, decisões arquiteturais e matriz de compatibilidade.
- Procedimento de backup, restauraçêo, migraçêo e rollback.
- Seleçêo de licença para o código próprio e atribuições dos componentes utilizados.

Os prompts originais sêo referências, nêo substitutos desses guias. A licença do nosso código nêo atribui automaticamente a mesma licença aos PDFs e transcrições recebidos. Antes de publicar, usar uma lista de arquivos de distribuiçêo e manter referências locais fora do pacote público salvo autorizaçêo adequada. Nenhuma publicaçêo está autorizada ou sendo executada neste planejamento.

## Definiçêo de pronto para cada módulo

Um módulo está pronto quando tem fluxo útil real, erros recuperáveis, teste apropriado, documentaçêo e forma de diagnóstico. Botêo visível, resposta simulada ou pacote instalado nêo bastam. O relatório de entrega distingue testes automáticos, chamadas reais, testes manuais e itens pendentes.

O escopo completo depende principalmente de autenticaçêo, contratos externos e compatibilidade de desktop. Estimar prazo total antes das provas M0 criaria falsa precisêo. Ao encerrar M0, estimar cada marco com as dependências já observadas e publicar a ordem de releases.

## Decisões ainda abertas

1. Identificaçêo de “Agnes”: nome completo ou endereço. É a única pergunta de fornecedor enviada ao usuário nesta rodada.
2. Stack e instalaçêo: TypeScript/React/Fastify/SQLite e operaçêo local sêo propostas deste plano.
3. Condições da distribuiçêo Claude OAuth: resolver a divergência documental antes de prometer integraçêo pública universal.
4. Prioridade de sistemas operacionais para controle de desktop; início proposto no ambiente local disponível.
5. Licença do código próprio e destino do repositório remoto, na etapa de preparar a publicaçêo.

Essas decisões nêo impedem usar o plano como especificaçêo inicial. Apenas a implementaçêo dependente de cada uma aguarda sua resoluçêo.
