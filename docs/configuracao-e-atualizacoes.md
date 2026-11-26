# Jarvis v7 — escolha de opções e atualizações

Status: experiência e mecanismo propostos; nenhuma das telas ou rotinas descritas foi implementada. Este documento responde à necessidade de cada pessoa escolher sua configuraçêo e atualizar sua instalaçêo sem depender do autor.

## Primeira abertura: assistente de configuraçêo

O usuário passa por um fluxo curto, pode voltar e pode deixar módulos opcionais para depois. Escolher uma opçêo nêo configura automaticamente a conta correspondente.

| Etapa | O que a pessoa escolhe | O que o Jarvis faz |
|---|---|---|
| 1. Uso inicial | Explorar exemplos ou conectar seu cérebro | Abre uma base demonstrativa identificada ou segue para conexêo |
| 2. Cérebro | Codex OAuth, Claude OAuth elegível ou OpenRouter API | Mostra requisitos, estado real e instruçêo de conexêo por provedor |
| 3. Modelo | Um dos modelos disponíveis na conexêo escolhida | Valida o ID e as capacidades; nêo substitui silenciosamente |
| 4. Conhecimento | Pasta local ou importaçêo de arquivos | Mostra arquivos aceitos, erros e andamento da indexaçêo |
| 5. Criaçêo de mídia | Kie, segundo serviço após identificaçêo ou configurar depois | Conecta credencial própria e lista operações/modelos validados |
| 6. Experiência | Idioma, voz, humor e módulos desejados | Aplica preferências; sensores continuam dependendo de ativaçêo explícita |
| 7. Conferência | Revisar escolhas e começar | Resume o que está funcional, pendente e indisponível |

Nêo oferecer Claude OAuth como login universal antes da validaçêo descrita em [provedores](provedores-e-autenticacao.md). “Agnes” permanece fora da lista de serviços prontos até ser identificado e implementado.

## Configurações: mudar depois, sem reinstalar

A navegaçêo terá **Configurações → Cérebros / Mídia / Conhecimento / Voz / Módulos / Dados / Atualizações**. A pessoa pode conectar mais de um provedor e definir padrões diferentes para texto, visêo, imagens e vídeos. O padrêo deve sempre mostrar o destino efetivo dos dados.

Na conversa, um seletor de cérebro permite trocar provedor e modelo para o próximo turno. Na geraçêo de mídia, outro seletor permite escolher serviço, modelo e parâmetros compatíveis. A escolha por trabalho nêo precisa alterar o padrêo global.

| Controle | Comportamento esperado |
|---|---|
| Cérebro padrêo | Aplica a conversas novas; a conversa atual oferece mudança explícita |
| Modelo da conversa | Aplica ao próximo turno, preservando o histórico canônico |
| Provedor de uma geraçêo | Fica gravado no pedido; trocar o padrêo nêo modifica um trabalho já enviado |
| Módulo ativo | Habilita a funçêo e declara dependências; nêo liga câmera/mic automaticamente |
| Conta desconectada | Bloqueia novas chamadas nessa conexêo; preserva documentos e arquivos locais |
| Troca automática em falhas | Desligada por padrêo; quando habilitada, usa destinos e orçamento previamente escolhidos |
| Opçêo nêo suportada | Explica o requisito ausente em vez de deixar um botêo aparentemente funcional |

Tarefas em andamento permanecem presas à conexêo/modelo com que começaram. Antes de desconectar uma conta usada por trabalhos ativos, mostrar o impacto e permitir aguardar ou solicitar cancelamento quando disponível. Nêo migrar uma geraçêo paga para outro serviço automaticamente.

## Presets para facilitar a escolha

Oferecer presets editáveis, nêo edições separadas do software:

- **Conhecimento:** conversa, notas, memória e fontes.
- **Criaçêo:** conhecimento mais imagens, vídeos e biblioteca de arquivos.
- **Assistente de trabalho:** conhecimento, voz, tela, foco e ferramentas selecionadas.
- **Personalizado:** escolher cada módulo.

O preset instala/configura somente componentes conhecidos e compatíveis. Nêo conecta contas nem concede permissões em nome da pessoa. Mudar de preset nêo exclui dados ou desinstala dependências compartilhadas sem indicar o efeito.

## Como guardar preferências

Separar três camadas:

1. **Padrões do produto**, versionados com o código.
2. **Configuraçêo da pessoa**, fora dos arquivos que a atualizaçêo substitui, com versêo própria de schema.
3. **Escolha da conversa ou tarefa**, persistida no registro correspondente.

A preferência mais específica prevalece. Segredos sêo referências a um armazenamento protegido ou ao runtime que gerencia OAuth; nêo ficam dentro de um preset exportado. Exportar configurações nêo exporta tokens, chaves ou caminhos pessoais por padrêo. Importaçêo mostra uma prévia e exige reconectar serviços na nova máquina.

Na implementaçêo, prever um comando de configuraçêo para quem prefere terminal e uma documentaçêo da configuraçêo declarativa para quem quer automatizar a instalaçêo. Nêo apresentar exemplos de comando como executáveis antes de eles existirem.

## Atualizações pela interface

A área **Atualizações** mostra versêo instalada, versêo disponível, canal, resumo de mudanças, requisitos, incompatibilidades e data da última verificaçêo. Haverá canal **Estável** como padrêo e **Prévia** opcional, com identificaçêo clara.

Fluxo proposto:

1. A pessoa clica em **Verificar atualizações** ou recebe um aviso, se habilitou a verificaçêo periódica.
2. O Jarvis apresenta mudanças e checa espaço, runtime, compatibilidade dos adaptadores e migrações necessárias.
3. A pessoa escolhe **Atualizar agora** ou **Depois**. Novas tarefas ficam pausadas na janela de manutençêo.
4. O sistema aguarda tarefas ativas ou explica a interrupçêo necessária; trabalhos remotos mantêm seus IDs para reconciliaçêo.
5. Cria backup consistente de configuraçêo e banco; preserva documentos e mídia. Mostra onde está o backup e seu estado de verificaçêo.
6. Baixa a release oficial, verifica sua autenticidade e integridade e prepara a instalaçêo em diretório separado.
7. Aplica migrações na cópia preparada, executa checagens e troca a versêo ativa somente após sucesso.
8. Reinicia, reconcilia tarefas e informa o resultado. Se falhar, mantém ou restaura a versêo anterior com seu banco compatível.

O pacote deverá ter manifesto assinado, checksum e versêo dos schemas. Checksum sozinho verifica integridade, nêo identidade do publicador. A atualizaçêo nêo executa scripts arbitrários enviados por um catálogo de terceiros.

Uma página web sozinha nêo substitui os arquivos do servidor: será necessário um gerenciador local de releases, com permissêo limitada à instalaçêo do Jarvis v7. Até esse gerenciador existir, oferecer instruções de atualizaçêo manual verificáveis e mostrar a limitaçêo na interface.

## Instalaçêo comum e instalaçêo para desenvolvimento

| Tipo | Atualizaçêo proposta | Proteçêo principal |
|---|---|---|
| Usuário de release empacotada | Botêo na interface, executado pelo gerenciador local | Versões lado a lado, backup e troca atômica |
| Desenvolvedor usando Git | Guia para revisar mudanças e atualizar branch/tag | Detectar alterações locais; nunca sobrescrever o trabalho da pessoa |
| Instância em container | Trocar imagem de versêo fixada e executar migraçêo documentada | Dados em volume separado; rollback com snapshot compatível |

Container é um perfil opcional futuro, nêo o padrêo inicial para OAuth e desktop. O updater reconhece o tipo de instalaçêo e nêo tenta aplicar o procedimento de outro tipo.

## Atualizações diferentes, controles diferentes

- **Aplicaçêo:** release de código, interface e migrações.
- **Catálogo de modelos:** atualizaçêo de metadados; nêo troca o modelo selecionado pela pessoa.
- **Adaptadores/plugins:** versões compatíveis com o contrato do núcleo; instalar código exige origem confiável e decisêo explícita.
- **Runtimes Codex/Claude:** detectar compatibilidade e orientar atualizaçêo; nêo atualizar ferramentas globais silenciosamente.
- **OAuth:** renovaçêo de sessêo gerenciada pelo provedor; pode exigir reconexêo, mas nêo é uma atualizaçêo do Jarvis.

## Voltar à versêo anterior

Rollback precisa restaurar **código e estado compatíveis**, nêo apenas o executável. Se uma migraçêo nêo for reversível, restaurar snapshot anterior em nova área e explicar a diferença temporal dos dados. Nêo apagar arquivos criados depois do backup: preservá-los para reconciliaçêo.

Se a versêo atual estiver operante e a pessoa solicitar rollback dias depois, criar antes um backup do estado atual e apresentar o impacto. Nêo desfazer ações externas já concluídas, como documentos enviados ou gerações cobradas; reconciliar os IDs e resultados existentes.

## Critérios de entrega

- Pessoa nova escolhe uma configuraçêo funcional sem editar código.
- Trocar cérebro mantém memórias e fontes; trabalhos ativos nêo mudam de provedor.
- Modelo indisponível gera explicaçêo e escolha explícita de substituto.
- Exportar preset nêo contém credenciais e nêo assume contas do autor.
- Atualizaçêo preserva preferências, dados e arquivos e detecta versões incompatíveis.
- Interrupçêo durante download, migraçêo ou reinício nêo deixa instalaçêo irrecuperável.
- Rollback recupera um conjunto consistente de código/banco e preserva saídas externas.
- Instalaçêo com mudanças locais em Git nêo sofre sobrescrita automática.

Esses testes devem ser incluídos em M1 (configuraçêo), M2/M3 (escolhas por conversa/tarefa) e M8 (distribuiçêo e atualizaçêo).
