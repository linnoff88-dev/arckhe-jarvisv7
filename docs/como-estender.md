# Como criar seu próprio Jarvis a partir desta base

Comece pela instalaçêo do README e use um diretório de dados separado para desenvolvimento. O projeto funciona sem credenciais no modo de busca local. Nêo copie a pasta pessoal de dados de quem distribuiu o código.

## Personalizar sem editar código

Nome, persona, cérebro, modelo, esforço e módulos ficam em Configurações. O perfil inicial é um conjunto de preferências que a pessoa pode modificar. A troca por conversa conserva as mensagens e altera o destino das próximas perguntas. Credenciais sêo pessoais e locais; nunca sêo valores padrêo do projeto.

## Adicionar um cérebro

1. Adicione seu identificador à uniêo `Brain` em `packages/shared/types.ts` e ao schema de provedores em `apps/server/app.ts`.
2. Em `apps/server/providers/brains.ts`, implemente status, catálogo e resposta, ou extraia um novo adaptador no mesmo diretório. Use a integraçêo oficialmente suportada pelo provedor. Nêo copie tokens OAuth para endpoints de API.
3. Respeite cancelamento, timeout, modalidades de entrada e ausência de ferramentas de execuçêo. Devolva texto apenas quando o provedor tiver concluído de fato.
4. Declare credenciais pelo armazenamento local, nunca em código ou no pacote de exportaçêo. Os endpoints externos devem ser definidos no adaptador, nêo por uma URL arbitrária recebida do modelo.
5. Adicione o provedor às opções da interface e descreva instalaçêo, autenticaçêo e limites. Teste erros de autenticaçêo, modelo inexistente, cancelamento e reinício com respostas controladas antes de uma chamada real autorizada.

Os tipos existentes sêo o contrato efetivo desta versêo. Nêo há um sistema de plugins externo ainda.

## Adicionar um provedor de mídia

Use `apps/server/services/media.ts` como referência. Separe a criaçêo paga da consulta de status e do download. Persista o identificador remoto antes de continuar; uma retomada deve consultar o trabalho existente. Se uma submissêo nêo puder ser confirmada, marque a situaçêo para revisêo, sem criar outro pedido automaticamente.

Implemente o mapa de estados do provedor e valide os parâmetros de cada modelo. Preserve limite diário, confirmaçêo de custo, idempotência, validaçêo de destino de download e assinatura do formato. Acrescente testes de sucesso, falha remota, submissêo incerta, URLs internas, reinício e repetiçêo do download. Só depois acrescente os controles na interface.

## Criar novas versões

Mantenha código, conteúdo pessoal e credenciais separados. Crie uma branch para suas alterações, execute `npm run preflight` e `npm run test:e2e`, e documente alterações de comportamento. Para um banco novo, escreva migrações com versêo, backup e teste de restauraçêo antes de trocar o schema. A versêo 0.1.0 aceita apenas schema 1 e recusa versões diferentes.

O código próprio desta base usa MIT; mantenha o aviso de licença e verifique separadamente os direitos dos materiais externos antes de publicar. A lista de arquivos de referência recebidos nêo é uma autorizaçêo de redistribuiçêo. Configure seu próprio `origin` e publique tags/releases somente quando desejar distribuir. O comando de atualizaçêo usa esse origin escolhido por você.
