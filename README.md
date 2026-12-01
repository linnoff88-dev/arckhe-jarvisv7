ï»¿# Jarvis v7

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

**[Guia pêÂºblico de uso](https://linnoff88-dev.github.io/arckhe-/guia/)** êÂ· [VersêÂµes](https://github.com/linnoff88-dev/arckhe-jarvisv7/releases)

Assistente pessoal local e base de referêÂªncia para criar seu prêÂ³prio Jarvis. Interface em portuguêÂªs, conhecimento persistente e escolha de cêÂ©rebro por conversa: **Codex OAuth, Claude OAuth ou OpenRouter API**. Imagens e vêÂ­deos pela **Kie**.

Esta entrega êÂ© a versêÂ£o **0.2.0**. O [estado de implementaêÂ§êÂ£o](docs/estado-da-implementacao.md) separa o que funciona do que ainda estêÂ¡ no plano. O nome do projeto continua Jarvis v7; 0.1.0 êÂ© a versêÂ£o do software.

## Novidade: JEV Reflex ê¢â¬â cinco decisêÂµes antes da resposta

O **JEV real** orienta o chat antes do cêÂ©rebro principal: destino do pedido,
completude, direcionamento ao assistente, necessidade de aêÂ§êÂ£o e cobertura das notas.
Ative **ConfiguraêÂ§êÂµes ê¢â â PreferêÂªncias ê¢â â JEV êÂ· roteamento Reflex**, usando sua conexêÂ£o
OpenRouter. O painel Reflex mostra modelo, probabilidades, latêÂªncia e custo reportado.
HêÂ¡ consumo de API; em falha, o chat continua com fallback local explicitamente identificado.

[Como funciona e limites](docs/jev-reflex.md) êÂ·
[Jarvis Modelo: base reutilizêÂ¡vel com JEV](https://linnoff88-dev.github.io/arckhe-/guia/)

## Instalar e abrir

Requer **Node.js 24** e npm. Para PDFs com texto, instale `pdftotext` (no Ubuntu/Debian: pacote `poppler-utils`). Codex e Claude sêÂ£o opcionais; instale os runtimes oficiais para usar essas contas.

```bash
git clone https://github.com/linnoff88-dev/jarvisv7.git
cd jarvisv7
npm ci
npm run preflight
npm start
```

Abra **http://127.0.0.1:4700**. Escolha um perfil no primeiro acesso; as notas de exemplo sêÂ£o fictêÂ­cias e opcionais. O servidor escuta apenas nesta mêÂ¡quina. Um celular precisa de uma instalaêÂ§êÂ£o ou acesso remoto êÂ  mêÂ¡quina; a interface responsiva nêÂ£o abre a aplicaêÂ§êÂ£o na rede.

NêÂ£o êÂ© preciso configurar um serviêÂ§o para explorar notas e a busca local, que devolve trechos e nêÂ£o produz respostas por IA.

## Escolher cêÂ©rebro e mêÂ³dulos

1. Em **ConfiguraêÂ§êÂµes ê¢â â ConexêÂµes**, conecte os serviêÂ§os desejados.
2. **Codex:** use a conta ChatGPT do runtime oficial. Um login existente êÂ© reconhecido; o botêÂ£o Conectar inicia o fluxo no navegador.
3. **Claude:** execute `claude auth login` no terminal. Habilite a integraêÂ§êÂ£o pessoal em CêÂ©rebro; veja as [condiêÂ§êÂµes e limites de autenticaêÂ§êÂ£o](docs/provedores-e-autenticacao.md).
4. **OpenRouter / Kie:** cole sua prêÂ³pria credencial no campo local do serviêÂ§o. Os tokens OAuth dos CLIs nêÂ£o sêÂ£o lidos ou reutilizados como chaves de API.
5. Em **CêÂ©rebro**, selecione provedor, modelo e esforêÂ§o. O catêÂ¡logo Codex vem da instalaêÂ§êÂ£o/conta; OpenRouter vem do serviêÂ§o. Claude usa aliases oficiais do runtime.
6. No campo de conversa, clique no provedor para trocar o cêÂ©rebro daquela conversa mantendo o histêÂ³rico. O prêÂ³ximo provedor receberêÂ¡ o histêÂ³rico limitado e as notas selecionadas.
7. Em **PreferêÂªncias**, habilite voz, compartilhamento de tela, mêÂ­dia e foco; ajuste a personalidade e o limite diêÂ¡rio de pedidos de mêÂ­dia.

Mais esforêÂ§o pode consumir mais tempo e cota. Use `medium` para o cotidiano e aumente quando a tarefa exigir. Os valores disponêÂ­veis dependem do modelo.

## Usar

- Importe Markdown, TXT e PDFs textuais em **Conhecimento**; edite e remova documentos pela prêÂ³pria interface.
- Escreva **ê¢â¬ÅLembre queê¢â¬Â¦ê¢â¬Â** para salvar uma memêÂ³ria de verdade. Revise em **MemêÂ³rias**.
- Pergunte sobre os documentos. As fontes abrem o trecho preservado no momento da resposta, alêÂ©m de permitir abrir o documento atual.
- Consulte o **HistêÂ³rico** da conversa, inclusive em telas pequenas.
- O mapa conecta referêÂªncias por têÂ­tulo e `[[links]]`; nêÂ£o infere relaêÂ§êÂµes semêÂ¢nticas.
- Compartilhe explicitamente a tela e envie um frame junto da pergunta a um modelo com visêÂ£o. NêÂ£o hêÂ¡ observaêÂ§êÂ£o contêÂ­nua ou controle do computador.
- O microfone usa reconhecimento do navegador quando disponêÂ­vel, que pode depender de serviêÂ§o remoto. A fala depende das vozes do navegador. NêÂ£o êÂ© um modo de voz continuamente ativo.
- No **EstêÂºdio**, escolha imagem/vêÂ­deo, confirme o consumo do provedor e acompanhe o trabalho. Arquivos gerados sêÂ£o baixados para sua biblioteca. Pedidos enviados êÂ  Kie nêÂ£o podem ser cancelados por esta interface.
- **Foco** êÂ© um temporizador manual persistente, com pausa e registro de distraêÂ§êÂµes.

## Dados, backup e atualizaêÂ§êÂ£o

O banco SQLite, a biblioteca e as credenciais locais ficam em `data/`, fora do Git. `JARVIS_DATA_DIR` permite outra localizaêÂ§êÂ£o. Prefira caminho absoluto. A exportaêÂ§êÂ£o JSON nêÂ£o contêÂ©m credenciais e inclui notas, memêÂ³rias, configuraêÂ§êÂµes e histêÂ³rico; a importaêÂ§êÂ£o da interface adiciona somente notas/memêÂ³rias.

O snapshot da interface copia o banco com o servidor ativo. Para um backup de banco **e mêÂ­dia**, pare o servidor e execute:

```bash
npm run backup -- --stopped
```

O comando informa a pasta criada e as instruêÂ§êÂµes de restauraêÂ§êÂ£o. Credenciais ficam fora desse backup; reconecte-as apêÂ³s restaurar. Para copiar credenciais manualmente, preserve as permissêÂµes e proteja tambêÂ©m a chave local de criptografia.

Para uma instalaêÂ§êÂ£o clonada de um repositêÂ³rio com releases, configure `JARVIS_RELEASE_REPO=linnoff88-dev/jarvisv7` para consultar versêÂµes na interface. Para instalar uma tag publicada, com o servidor parado e o Git sem alteraêÂ§êÂµes:

```bash
npm run update -- v0.1.1 --stopped
```

`v0.1.1` êÂ© um exemplo, nêÂ£o uma release existente. O comando faz backup, busca a tag do seu `origin`, instala dependêÂªncias e executa testes/build. NêÂ£o reinicia o servidor. Em falha, informa a revisêÂ£o anterior; a restauraêÂ§êÂ£o do banco deve respeitar o schema. PersonalizaêÂ§êÂµes de comportamento ficam nas configuraêÂ§êÂµes; mudanêÂ§as no cêÂ³digo devem ficar em sua branch e ser integradas conscientemente. NêÂ£o hêÂ¡ atualizaêÂ§êÂ£o automêÂ¡tica em segundo plano.

O arquivo `.env.example` documenta opêÂ§êÂµes; nêÂ£o êÂ© carregado automaticamente. Exporte as variêÂ¡veis no shell ou use o mecanismo do seu gerenciador de processos.

## Desenvolver e contribuir

```bash
npm run dev       # servidor, porta 4700
npm run dev:web   # segundo terminal, interface em 5173
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

- `apps/server`: API local, armazenamento, fila e adaptadores.
- `apps/web`: aplicaêÂ§êÂ£o React, estilos e componentes.
- `packages/shared`: tipos e preferêÂªncias padrêÂ£o.
- `scripts`: diagnêÂ³stico, backup e atualizaêÂ§êÂ£o.
- `tests`: regras de persistêÂªncia, API, fila e navegador.
- `docs`: anêÂ¡lise dos materiais, arquitetura, decisêÂµes e roteiro.
- [Guia de extensêÂ£o](docs/como-estender.md): como adicionar um cêÂ©rebro ou provedor de mêÂ­dia.

Nunca envie `data/`, arquivos `.env` ou tokens em uma contribuiêÂ§êÂ£o. Os materiais de terceiros recebidos em `docs/` sêÂ£o referêÂªncias locais e estêÂ£o excluêÂ­dos da distribuiêÂ§êÂ£o; este projeto nêÂ£o presume autorizaêÂ§êÂ£o para republicêÂ¡-los.

## LicenêÂ§a

CêÂ³digo prêÂ³prio sob [MIT](LICENSE). A licenêÂ§a nêÂ£o abrange os PDFs, transcriêÂ§êÂµes e prompt packs de terceiros usados como referêÂªncia, nem substitui as licenêÂ§as das dependêÂªncias.

## Resolver problemas

| SituaêÂ§êÂ£o | O que fazer |
|---|---|
| `npm`/Node incompatêÂ­vel | Instale Node 24, execute `npm ci` e `npm run doctor`. |
| Porta ocupada | Encerre a instêÂ¢ncia antiga ou execute `PORT=4703 npm start`. Abra a mesma porta no navegador. |
| Codex/Claude ausente | Instale o CLI oficial do provedor e confira `codex --version` ou `claude --version`. Execute o login da sua conta. |
| Modelo indisponêÂ­vel | Atualize o runtime e escolha novamente um modelo no catêÂ¡logo; a disponibilidade depende da conta. |
| Claude nêÂ£o responde | Confira `claude auth status`, o opt-in da integraêÂ§êÂ£o e os limites da conta. |
| OpenRouter/Kie retorna erro | Confira credencial, saldo, modelo e os detalhes em Trabalhos. Credencial salva nêÂ£o êÂ© confirmaêÂ§êÂ£o de saldo. |
| MêÂ­dia com submissêÂ£o incerta | Confira o histêÂ³rico da Kie antes de criar outro pedido; o anterior pode ter sido cobrado. |
| PDF sem texto | Execute OCR externamente ou use um PDF textual; a importaêÂ§êÂ£o nêÂ£o faz OCR. |
| Mapa sem conexêÂµes | Inclua `[[TêÂ­tulo exato]]` de outro documento em uma nota; a lista acessêÂ­vel permanece disponêÂ­vel. |
| Voz/tela indisponêÂ­vel | Confira permissêÂµes e suporte do navegador; use texto quando o recurso nêÂ£o estiver disponêÂ­vel. |
| Interface antiga apêÂ³s recompilar | Reinicie o servidor de produêÂ§êÂ£o e recarregue a pêÂ¡gina. |

Para restaurar um backup completo, pare o servidor, escolha uma pasta de dados **vazia**, copie para ela `jarvis.sqlite` e `assets/` do backup e inicie com `JARVIS_DATA_DIR=/caminho/da/pasta npm start`. Reconecte credenciais. Use a versêÂ£o do software compatêÂ­vel com o schema do backup. Mantenha a pasta antiga atêÂ© conferir a restauraêÂ§êÂ£o.

## DocumentaêÂ§êÂ£o completa

O README êÂ© a entrada de instalaêÂ§êÂ£o e operaêÂ§êÂ£o. Os detalhes têÂ©cnicos estêÂ£o nos documentos abaixo; funêÂ§êÂµes futuras estêÂ£o identificadas como planejamento.

| Documento | ConteêÂºdo |
|---|---|
| [Estado da implementaêÂ§êÂ£o](docs/estado-da-implementacao.md) | Recursos entregues, limitaêÂ§êÂµes e o que ainda falta na versêÂ£o 0.1.0 |
| [AutenticaêÂ§êÂ£o e provedores](docs/provedores-e-autenticacao.md) | OAuth, APIs, condiêÂ§êÂµes de integraêÂ§êÂ£o e referêÂªncias oficiais |
| [Como estender](docs/como-estender.md) | Adicionar um cêÂ©rebro, um provedor de mêÂ­dia ou criar sua prêÂ³pria versêÂ£o |
| [ConfiguraêÂ§êÂ£o e atualizaêÂ§êÂµes](docs/configuracao-e-atualizacoes.md) | VisêÂ£o planejada de perfis, configuraêÂ§êÂ£o e evoluêÂ§êÂ£o; consulte o estado para o suporte atual |
| [Arquitetura e contratos](docs/arquitetura-e-contratos.md) | Contratos e arquitetura de referêÂªncia do plano completo |
| [Plano mestre](docs/plano-mestre-jarvis-v7.md) | Objetivo, escopo e decisêÂµes do projeto |
| [Roadmap e critêÂ©rios](docs/roadmap-e-criterios.md) | Fases futuras e critêÂ©rios de aceitaêÂ§êÂ£o |
| [AnêÂ¡lise consolidada](docs/analise-consolidada.md) | SêÂ­ntese dos materiais que orientaram a base |
| [ValidaêÂ§êÂ£o 0.1.0](docs/validacao-0.1.0.md) | Testes executados, integraêÂ§êÂ£o OAuth real, limites e revisêÂ£o visual |
| [Produto](PRODUCT.md) e [design](DESIGN.md) | IntenêÂ§êÂ£o do produto e padrêÂµes da interface construêÂ­da |
| [Changelog](CHANGELOG.md) | HistêÂ³rico de versêÂµes |
| [êÂndice de docs](docs/README.md) | Documentos complementares e inventêÂ¡rio histêÂ³rico |

Os PDFs e prompt packs originais foram recebidos para anêÂ¡lise local e nêÂ£o acompanham o clone pêÂºblico. Sua ausêÂªncia nêÂ£o impede instalar, testar ou adaptar o aplicativo.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>