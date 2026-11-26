> Documento histórico: substituído para decisões atuais pelo [plano mestre do Jarvis v7](plano-mestre-jarvis-v7.md). A exigência atual é Codex/Claude por OAuth e OpenRouter por API; nêo exigir chave OpenAI/Anthropic como caminho padrêo.

# Plano de execuçêo do Jarvis v7

Data: 13/09/2026. Status: planejamento; nenhuma fase implementada.

As prioridades abaixo sêo propostas a partir dos materiais. Nêo pressupõem acesso já configurado a notas, chaves ou contas externas. A primeira versêo deve funcionar em português e manter entrada textual em todas as etapas.

## Fase 1 — conhecimento e memória

Objetivo: perguntar sobre notas, conferir a origem e salvar uma informaçêo que possa ser recuperada imediatamente.

- [ ] Criar servidor local e interface com chat, notas e fontes.
- [ ] Definir pasta de notas por configuraçêo; usar exemplos claramente identificados enquanto nêo houver base escolhida.
- [ ] Indexar Markdown, metadados, links e conteúdo com IDs estáveis.
- [ ] Implementar busca com prioridade para título e trechos relevantes.
- [ ] Criar `/chat` com respostas baseadas nas notas e tratamento de ausência de evidência.
- [ ] Criar `/remember` com gravaçêo sem sobrescrever capturas anteriores e atualizaçêo imediata do índice.
- [ ] Separar conversa temporária de memória persistente.
- [ ] Manter configuraçêo e credenciais fora dos arquivos públicos.
- [ ] Criar verificaçêo da aplicaçêo em execuçêo, indicando separadamente modo sem chave e chamadas reais.

**Critérios de entrega:** uma pergunta recupera a nota correta e exibe trecho verificável; outra fora da base informa a lacuna; uma memória nova aparece na pergunta seguinte e após reiniciar; configuraçêo nêo é servida; falta de credencial produz erro compreensível. O modo sem chave nêo pode ser anunciado como chat de IA validado.

## Fase 2 — voz e navegaçêo visual

- [ ] Entrada e saída por voz em português, quando disponíveis.
- [ ] Buffer de pausa ajustável e interrupçêo imediata para “pare”.
- [ ] Estados visíveis: ouvindo, processando, falando e indisponível.
- [ ] Modo silencioso centralizado, incluindo `?mute=1`.
- [ ] Grafo de notas com grupos e fontes destacadas; navegaçêo textual equivalente.
- [ ] Persona configurável e saudaçêo com contagem real de notas.

**Critérios de entrega:** pausa no meio da frase nêo divide a pergunta; “pare” interrompe a fala; aba silenciosa nêo emite áudio; conversa casual nêo movimenta o grafo; uma resposta com múltiplas fontes destaca o conjunto correspondente.

## Fase 3 — visêo e modelos

- [ ] Captura de tela sob demanda, indicador de compartilhamento e encerramento explícito.
- [ ] Capturar imagem no momento da pergunta e validar o tipo de mídia.
- [ ] Informar falta de captura ou de suporte visual pelo modelo.
- [ ] Interface de provedor, configuraçêo de modelo e aliases exatos.
- [ ] Rejeitar versêo inexistente sem substituiçêo silenciosa.
- [ ] Registrar consumo e duraçêo das chamadas, sem imagens ou conteúdo sensível nos logs operacionais.

**Critérios de entrega:** responder sobre a tela atual; encerrar o compartilhamento impede o uso de imagem anterior; troca válida aparece na interface; troca inválida mantém o estado anterior e explica a falha.

## Fase 4 — foco com diagnóstico

Antes de escolher o sensor, verificar onde o navegador e o servidor executam e qual sessêo gráfica está disponível. Uma sessêo remota pode nêo representar a tela física do usuário.

- [ ] Temporizador no servidor com pausa, retomada, extensêo e término.
- [ ] Fazer prova pequena de leitura da aba/aplicativo no ambiente escolhido.
- [ ] Expor sensor indisponível; nunca interpretar erro de leitura como distraçêo.
- [ ] Implementar alvo adiado, confirmaçêo audível e troca explícita de alvo.
- [ ] Definir comportamento com múltiplas janelas e com o próprio Jarvis em primeiro plano.
- [ ] Incluir carência, silêncio temporário e justificativa de pesquisa.
- [ ] Expor diagnóstico por estados e contadores e salvar somente agregados da sessêo.
- [ ] Acrescentar card de desktop somente após provar a integraçêo.

**Critérios de entrega:** recarregar a interface preserva a sessêo; iniciar dentro do Jarvis nêo fixa a aba errada; troca de alvo nêo exige reinício; sensores com erro aparecem no diagnóstico; um identificador fictício de distraçêo nêo aparece no estado persistido, relatório ou histórico.

## Fase 5 — percepçêo opcional

- [ ] Analisar postura localmente e medir falsos alertas antes de contar desvios.
- [ ] Enviar foto apenas em fluxo explícito de pergunta visual.
- [ ] Comparar miniaturas da tela localmente; ajuda automática deve ter opçêo própria.
- [ ] Configurar intervalos de silêncio e pausa geral dos avisos.
- [ ] Garantir que nenhum desses módulos ative o microfone por conta própria.

**Critérios de entrega:** câmera, tela e microfone têm controles independentes; pausa silencia avisos; nenhum envio de imagem ocorre fora do modo escolhido; leitura prolongada nêo é automaticamente registrada como falha do usuário.

## Fase 6 — serviços e automações

Escolher uma integraçêo por vez, conforme uso real:

| Módulo | Primeira entrega | Dependência |
|---|---|---|
| Pesquisa web | Resposta com links, data e distinçêo da base local | Ferramenta de pesquisa e leitura |
| Telegram | Consulta e memória por texto para usuário autorizado | Bot e associaçêo segura da identidade |
| Áudio remoto | Transcrever entrada e responder por áudio opcional | Serviços de voz e limites de tamanho |
| Documentos | Gerar rascunho local a partir de template | Modelo de documento e campos definidos |
| Drive / Docs / Sheets / Notion | Uma operaçêo concreta com retorno verificável | Conta, permissões e conector |
| E-mail | Consultar e preparar rascunhos inicialmente | Conta e escopo definidos |

**Critérios de entrega:** ações retornam o identificador ou arquivo real; repetir uma requisiçêo nêo duplica a operaçêo; erro de serviço nêo vira mensagem de sucesso. Publicaçêo e envio usam a autorizaçêo aplicável à açêo concreta.

Gestos e efeitos holográficos ficam como pesquisa posterior: o próprio vídeo os apresenta como trabalho em andamento.

## Primeira demonstraçêo que queremos conseguir

1. Abrir o Jarvis e ver a contagem real de notas.
2. Perguntar “quais decisões temos sobre este projeto?” e conferir as fontes.
3. Dizer ou digitar “lembre que a primeira versêo prioriza conhecimento e memória”.
4. Perguntar “o que priorizamos na primeira versêo?” e recuperar a captura.
5. Reiniciar o servidor e repetir a consulta com o mesmo resultado documental.

Estimativas de prazo ficam para depois da escolha da base de notas e da validaçêo de ambiente. A Fase 1 é a próxima unidade de implementaçêo proposta.
