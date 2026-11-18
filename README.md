# Jarvis v7

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

**[Guia pÃºblico de uso](https://inematds.github.io/jarvisv7/guia/)** Â· [VersÃµes](https://github.com/inematds/jarvisv7/releases)

Assistente pessoal local e base de referÃªncia para criar seu prÃ³prio Jarvis. Interface em portuguÃªs, conhecimento persistente e escolha de cÃ©rebro por conversa: **Codex OAuth, Claude OAuth ou OpenRouter API**. Imagens e vÃ­deos pela **Kie**.

Esta entrega Ã© a versÃ£o **0.2.0**. O [estado de implementaÃ§Ã£o](docs/estado-da-implementacao.md) separa o que funciona do que ainda estÃ¡ no plano. O nome do projeto continua Jarvis v7; 0.1.0 Ã© a versÃ£o do software.

## Novidade: JEV Reflex â€” cinco decisÃµes antes da resposta

O **JEV real** orienta o chat antes do cÃ©rebro principal: destino do pedido,
completude, direcionamento ao assistente, necessidade de aÃ§Ã£o e cobertura das notas.
Ative **ConfiguraÃ§Ãµes â†’ PreferÃªncias â†’ JEV Â· roteamento Reflex**, usando sua conexÃ£o
OpenRouter. O painel Reflex mostra modelo, probabilidades, latÃªncia e custo reportado.
HÃ¡ consumo de API; em falha, o chat continua com fallback local explicitamente identificado.

[Como funciona e limites](docs/jev-reflex.md) Â·
[Jarvis Modelo: base reutilizÃ¡vel com JEV](https://inematds.github.io/jarvismodelo/guia/)

## Instalar e abrir

Requer **Node.js 24** e npm. Para PDFs com texto, instale `pdftotext` (no Ubuntu/Debian: pacote `poppler-utils`). Codex e Claude sÃ£o opcionais; instale os runtimes oficiais para usar essas contas.

```bash
git clone https://github.com/inematds/jarvisv7.git
cd jarvisv7
npm ci
npm run preflight
npm start
```

Abra **http://127.0.0.1:4700**. Escolha um perfil no primeiro acesso; as notas de exemplo sÃ£o fictÃ­cias e opcionais. O servidor escuta apenas nesta mÃ¡quina. Um celular precisa de uma instalaÃ§Ã£o ou acesso remoto Ã  mÃ¡quina; a interface responsiva nÃ£o abre a aplicaÃ§Ã£o na rede.

NÃ£o Ã© preciso configurar um serviÃ§o para explorar notas e a busca local, que devolve trechos e nÃ£o produz respostas por IA.

## Escolher cÃ©rebro e mÃ³dulos

1. Em **ConfiguraÃ§Ãµes â†’ ConexÃµes**, conecte os serviÃ§os desejados.
2. **Codex:** use a conta ChatGPT do runtime oficial. Um login existente Ã© reconhecido; o botÃ£o Conectar inicia o fluxo no navegador.
3. **Claude:** execute `claude auth login` no terminal. Habilite a integraÃ§Ã£o pessoal em CÃ©rebro; veja as [condiÃ§Ãµes e limites de autenticaÃ§Ã£o](docs/provedores-e-autenticacao.md).
4. **OpenRouter / Kie:** cole sua prÃ³pria credencial no campo local do serviÃ§o. Os tokens OAuth dos CLIs nÃ£o sÃ£o lidos ou reutilizados como chaves de API.
5. Em **CÃ©rebro**, selecione provedor, modelo e esforÃ§o. O catÃ¡logo Codex vem da instalaÃ§Ã£o/conta; OpenRouter vem do serviÃ§o. Claude usa aliases oficiais do runtime.
6. No campo de conversa, clique no provedor para trocar o cÃ©rebro daquela conversa mantendo o histÃ³rico. O prÃ³ximo provedor receberÃ¡ o histÃ³rico limitado e as notas selecionadas.
7. Em **PreferÃªncias**, habilite voz, compartilhamento de tela, mÃ­dia e foco; ajuste a personalidade e o limite diÃ¡rio de pedidos de mÃ­dia.

Mais esforÃ§o pode consumir mais tempo e cota. Use `medium` para o cotidiano e aumente quando a tarefa exigir. Os valores disponÃ­veis dependem do modelo.

## Usar

- Importe Markdown, TXT e PDFs textuais em **Conhecimento**; edite e remova documentos pela prÃ³pria interface.
- Escreva **â€œLembre queâ€¦â€** para salvar uma memÃ³ria de verdade. Revise em **MemÃ³rias**.
- Pergunte sobre os documentos. As fontes abrem o trecho preservado no momento da resposta, alÃ©m de permitir abrir o documento atual.
- Consulte o **HistÃ³rico** da conversa, inclusive em telas pequenas.
- O mapa conecta referÃªncias por tÃ­tulo e `[[links]]`; nÃ£o infere relaÃ§Ãµes semÃ¢nticas.
- Compartilhe explicitamente a tela e envie um frame junto da pergunta a um modelo com visÃ£o. NÃ£o hÃ¡ observaÃ§Ã£o contÃ­nua ou controle do computador.
- O microfone usa reconhecimento do navegador quando disponÃ­vel, que pode depender de serviÃ§o remoto. A fala depende das vozes do navegador. NÃ£o Ã© um modo de voz continuamente ativo.
- No **EstÃºdio**, escolha imagem/vÃ­deo, confirme o consumo do provedor e acompanhe o trabalho. Arquivos gerados sÃ£o baixados para sua biblioteca. Pedidos enviados Ã  Kie nÃ£o podem ser cancelados por esta interface.
- **Foco** Ã© um temporizador manual persistente, com pausa e registro de distraÃ§Ãµes.

## Dados, backup e atualizaÃ§Ã£o

O banco SQLite, a biblioteca e as credenciais locais ficam em `data/`, fora do Git. `JARVIS_DATA_DIR` permite outra localizaÃ§Ã£o. Prefira caminho absoluto. A exportaÃ§Ã£o JSON nÃ£o contÃ©m credenciais e inclui notas, memÃ³rias, configuraÃ§Ãµes e histÃ³rico; a importaÃ§Ã£o da interface adiciona somente notas/memÃ³rias.

O snapshot da interface copia o banco com o servidor ativo. Para um backup de banco **e mÃ­dia**, pare o servidor e execute:

```bash
npm run backup -- --stopped
```

O comando informa a pasta criada e as instruÃ§Ãµes de restauraÃ§Ã£o. Credenciais ficam fora desse backup; reconecte-as apÃ³s restaurar. Para copiar credenciais manualmente, preserve as permissÃµes e proteja tambÃ©m a chave local de criptografia.

Para uma instalaÃ§Ã£o clonada de um repositÃ³rio com releases, configure `JARVIS_RELEASE_REPO=inematds/jarvisv7` para consultar versÃµes na interface. Para instalar uma tag publicada, com o servidor parado e o Git sem alteraÃ§Ãµes:

```bash
npm run update -- v0.1.1 --stopped
```

`v0.1.1` Ã© um exemplo, nÃ£o uma release existente. O comando faz backup, busca a tag do seu `origin`, instala dependÃªncias e executa testes/build. NÃ£o reinicia o servidor. Em falha, informa a revisÃ£o anterior; a restauraÃ§Ã£o do banco deve respeitar o schema. PersonalizaÃ§Ãµes de comportamento ficam nas configuraÃ§Ãµes; mudanÃ§as no cÃ³digo devem ficar em sua branch e ser integradas conscientemente. NÃ£o hÃ¡ atualizaÃ§Ã£o automÃ¡tica em segundo plano.

O arquivo `.env.example` documenta opÃ§Ãµes; nÃ£o Ã© carregado automaticamente. Exporte as variÃ¡veis no shell ou use o mecanismo do seu gerenciador de processos.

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
- `apps/web`: aplicaÃ§Ã£o React, estilos e componentes.
- `packages/shared`: tipos e preferÃªncias padrÃ£o.
- `scripts`: diagnÃ³stico, backup e atualizaÃ§Ã£o.
- `tests`: regras de persistÃªncia, API, fila e navegador.
- `docs`: anÃ¡lise dos materiais, arquitetura, decisÃµes e roteiro.
- [Guia de extensÃ£o](docs/como-estender.md): como adicionar um cÃ©rebro ou provedor de mÃ­dia.

Nunca envie `data/`, arquivos `.env` ou tokens em uma contribuiÃ§Ã£o. Os materiais de terceiros recebidos em `docs/` sÃ£o referÃªncias locais e estÃ£o excluÃ­dos da distribuiÃ§Ã£o; este projeto nÃ£o presume autorizaÃ§Ã£o para republicÃ¡-los.

## LicenÃ§a

CÃ³digo prÃ³prio sob [MIT](LICENSE). A licenÃ§a nÃ£o abrange os PDFs, transcriÃ§Ãµes e prompt packs de terceiros usados como referÃªncia, nem substitui as licenÃ§as das dependÃªncias.

## Resolver problemas

| SituaÃ§Ã£o | O que fazer |
|---|---|
| `npm`/Node incompatÃ­vel | Instale Node 24, execute `npm ci` e `npm run doctor`. |
| Porta ocupada | Encerre a instÃ¢ncia antiga ou execute `PORT=4703 npm start`. Abra a mesma porta no navegador. |
| Codex/Claude ausente | Instale o CLI oficial do provedor e confira `codex --version` ou `claude --version`. Execute o login da sua conta. |
| Modelo indisponÃ­vel | Atualize o runtime e escolha novamente um modelo no catÃ¡logo; a disponibilidade depende da conta. |
| Claude nÃ£o responde | Confira `claude auth status`, o opt-in da integraÃ§Ã£o e os limites da conta. |
| OpenRouter/Kie retorna erro | Confira credencial, saldo, modelo e os detalhes em Trabalhos. Credencial salva nÃ£o Ã© confirmaÃ§Ã£o de saldo. |
| MÃ­dia com submissÃ£o incerta | Confira o histÃ³rico da Kie antes de criar outro pedido; o anterior pode ter sido cobrado. |
| PDF sem texto | Execute OCR externamente ou use um PDF textual; a importaÃ§Ã£o nÃ£o faz OCR. |
| Mapa sem conexÃµes | Inclua `[[TÃ­tulo exato]]` de outro documento em uma nota; a lista acessÃ­vel permanece disponÃ­vel. |
| Voz/tela indisponÃ­vel | Confira permissÃµes e suporte do navegador; use texto quando o recurso nÃ£o estiver disponÃ­vel. |
| Interface antiga apÃ³s recompilar | Reinicie o servidor de produÃ§Ã£o e recarregue a pÃ¡gina. |

Para restaurar um backup completo, pare o servidor, escolha uma pasta de dados **vazia**, copie para ela `jarvis.sqlite` e `assets/` do backup e inicie com `JARVIS_DATA_DIR=/caminho/da/pasta npm start`. Reconecte credenciais. Use a versÃ£o do software compatÃ­vel com o schema do backup. Mantenha a pasta antiga atÃ© conferir a restauraÃ§Ã£o.

## DocumentaÃ§Ã£o completa

O README Ã© a entrada de instalaÃ§Ã£o e operaÃ§Ã£o. Os detalhes tÃ©cnicos estÃ£o nos documentos abaixo; funÃ§Ãµes futuras estÃ£o identificadas como planejamento.

| Documento | ConteÃºdo |
|---|---|
| [Estado da implementaÃ§Ã£o](docs/estado-da-implementacao.md) | Recursos entregues, limitaÃ§Ãµes e o que ainda falta na versÃ£o 0.1.0 |
| [AutenticaÃ§Ã£o e provedores](docs/provedores-e-autenticacao.md) | OAuth, APIs, condiÃ§Ãµes de integraÃ§Ã£o e referÃªncias oficiais |
| [Como estender](docs/como-estender.md) | Adicionar um cÃ©rebro, um provedor de mÃ­dia ou criar sua prÃ³pria versÃ£o |
| [ConfiguraÃ§Ã£o e atualizaÃ§Ãµes](docs/configuracao-e-atualizacoes.md) | VisÃ£o planejada de perfis, configuraÃ§Ã£o e evoluÃ§Ã£o; consulte o estado para o suporte atual |
| [Arquitetura e contratos](docs/arquitetura-e-contratos.md) | Contratos e arquitetura de referÃªncia do plano completo |
| [Plano mestre](docs/plano-mestre-jarvis-v7.md) | Objetivo, escopo e decisÃµes do projeto |
| [Roadmap e critÃ©rios](docs/roadmap-e-criterios.md) | Fases futuras e critÃ©rios de aceitaÃ§Ã£o |
| [AnÃ¡lise consolidada](docs/analise-consolidada.md) | SÃ­ntese dos materiais que orientaram a base |
| [ValidaÃ§Ã£o 0.1.0](docs/validacao-0.1.0.md) | Testes executados, integraÃ§Ã£o OAuth real, limites e revisÃ£o visual |
| [Produto](PRODUCT.md) e [design](DESIGN.md) | IntenÃ§Ã£o do produto e padrÃµes da interface construÃ­da |
| [Changelog](CHANGELOG.md) | HistÃ³rico de versÃµes |
| [Ãndice de docs](docs/README.md) | Documentos complementares e inventÃ¡rio histÃ³rico |

Os PDFs e prompt packs originais foram recebidos para anÃ¡lise local e nÃ£o acompanham o clone pÃºblico. Sua ausÃªncia nÃ£o impede instalar, testar ou adaptar o aplicativo.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>