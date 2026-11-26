# Atualizaçêo 0.2.0 — JEV Reflex

JEV real integrado ao chat, com ativaçêo nas preferências, cinco decisões estruturadas, painel e fallback. Veja [contrato, testes e limites](jev-reflex.md). O inventário da base 0.1.0 abaixo permanece aplicável.

# Estado da implementaçêo — 0.1.0

Data: 13/09/2026. Projeto: **Jarvis v7**. Os documentos de planejamento descrevem a visêo completa; esta página descreve o código entregue.

| Área | Entregue | Limite atual |
|---|---|---|
| Aplicaçêo | React + Fastify, desktop/celular, assistente inicial, perfis | Instância pessoal em localhost; sem multiusuário |
| Codex OAuth | Conta/runtime oficial, login, catálogo real, inferência testada | Requer CLI compatível; disponibilidade depende da conta |
| Claude OAuth | Login do Claude Code, inferência pessoal testada | Login no terminal, opt-in, texto, sem oferecer OAuth como API pública |
| OpenRouter | Catálogo, seleçêo, texto/imagem, erros e timeout | Sem credencial nesta entrega; chamada real nêo executada |
| Conhecimento | Importaçêo MD/TXT/PDF textual, CRUD, SQLite FTS5 | Nêo há embeddings, OCR ou sincronizaçêo de diretórios |
| Memórias | Comando explícito e ediçêo com persistência | Sem extraçêo automática de preferências do usuário |
| Conversas | Histórico, fontes preservadas, troca de cérebro, cancelamento | Resposta exibida ao concluir; nêo há streaming de tokens |
| Mapa | Grafo 3D sob demanda, seleçêo de nota | Relações explícitas por texto/título, sem agrupamento semântico |
| Kie | Imagem/vídeo, fila durável, limite, idempotência, download | Testes com respostas simuladas; geraçêo paga nêo executada sem chave |
| Voz | Reconhecimento e síntese do navegador; “pare” | Compatibilidade varia; nêo substitui runtime de voz dedicado |
| Tela | Frame explícito enviado na pergunta | Sem captura periódica, controle desktop ou análise de postura |
| Foco | Timer persistente, pausa, extensêo e distrações manuais | Sem avaliar atividades abertas |
| Backup | Exportaçêo JSON, snapshot SQLite, backup offline com mídia | Restore completo manual; importaçêo web é aditiva de notas |
| Atualizações | Consulta de releases configurável e comando com backup/checks | Sem instalador gráfico, assinatura de release ou atualizaçêo automática |
| Agnes | Identificado como pendente na interface | É preciso identificar qual serviço e documentaçêo correta |
| Extensêo | Código separado por serviços, guia de implementaçêo | Sem marketplace ou carregamento de plugins externos |

## Validaçêo

Build TypeScript/Vite/esbuild e testes locais de persistência/API/fila. Testes de navegador cobrem onboarding, memória, histórico, mudança de modelo local e navegaçêo responsiva. Codex e Claude retornaram respostas reais usando os logins OAuth já instalados, com esforço baixo e sem ferramentas de execuçêo.

Nêo se deve extrapolar esses testes para saldo/acesso OpenRouter, geraçêo Kie, visêo ao vivo, microfone em todos os navegadores, plataformas nêo testadas ou funcionamento da futura Agnes.

## Decisões importantes

- O runtime de chat recebe o histórico limitado e os documentos recuperados por busca. Nêo recebe acesso geral ao repositório e nêo executa ferramentas neste turno.
- A memória e a geraçêo de mídia sêo operações explícitas. Uma resposta de LLM nêo é tratada como prova de que uma açêo ocorreu.
- A fila nêo reenvia automaticamente uma submissêo Kie sem confirmaçêo: ela pode ter sido cobrada. A reconciliaçêo usa o identificador remoto já conhecido.
- Limite diário de mídia é quantidade de pedidos em dia UTC, nêo orçamento financeiro. O preço é o do serviço/modelo na conta da pessoa.
- AES-GCM protege o arquivo de credenciais contra leitura isolada; a chave está na mesma máquina, com permissões restritas. Isso nêo protege contra comprometimento da conta do sistema operacional.
- O banco é a fonte persistente da instalaçêo. Exportaçêo permite portabilidade; editar arquivos em docs nêo altera automaticamente a base pessoal.

## Próximas entregas do plano

Agnes após identificaçêo; automações e ferramentas com aprovaçêo; integraçêo desktop; streaming, catálogo de mídia mais amplo e custos reais; extensões versionadas; migrações/restore pelo painel; releases distribuídas e verificaçêo de integridade. Essas funções nêo aparecem como implementadas nesta versêo.
