## Objetivo

Fornecer instruções concisas para agentes de código (Copilot/AI) trabalharem neste repositório Node.js + TypeScript (API de jogos).

Siga estas orientações ao criar/alterar código: foco em arquivos existentes, respeitar padrões e preferir alterações de baixo risco.

## Visão geral da arquitetura

- Projeto: API HTTP + WebSocket para jogos (socket.io). Entrada principal: `src/index.ts` (desenvolvimento) e `src/indexprod.ts` (produção).
- Rotas principais: `src/routes.ts` — registra endpoints de API e roteamento de controllers de jogos em `src/controllers/*`.
- Lógica de domínio: controllers (ex: `src/controllers/apicontroller.ts`, `src/controllers/sessioncontroller.ts`) e módulos de funções em `src/functions/*` (ex: `apifunctions.ts`, `allfunctions.ts`).
- Persistência: MySQL via `src/database/index.ts` (exporta `promisePool` usado pelos functions). Veja `src/functions/apifunctions.ts` para exemplos de consultas.
- Eventos internos: `src/serverEvents.ts` (EventEmitter) e socket.io integrado em `src/index.ts` — middleware adiciona `req.io` para permitir emissões dentro das requisições.

## Fluxos e decisões importantes

- Inicialização: `npm run dev` usa `ts-node-dev` para rodar `src/index.ts`. `npm run build` -> `tsc`; `npm start` espera `dist/indexprod.js`.
- HTTPS em dev: `src/index.ts` lê `server.key`/`server.crt` e cria um servidor HTTPS + HTTP. `src/indexprod.ts` usa apenas HTTP (configurada via `process.env.PORT`).
- Game mapping: `src/controllers/apicontroller.ts` mapeia `game_code` string para `codegame` numérico antes de montar `launch_url` — se adicionar jogos, atualize esse mapeamento OU mova para uma tabela/config externa.

## Convenções do repositório

- Tipos: TypeScript, não há uso extensivo de tipagem avançada nos helpers — siga os tipos existentes ao editar (ex: `Request, Response`, `RowDataPacket`).
- Banco: consultas SQL manuais via `promisePool.query(...)`. Funções retornam `res[0]` (array de rows) ou `ResultSetHeader` conforme exemplos em `src/functions/apifunctions.ts`.
- Logging: `src/logger` é usado via `logger.info/error` — preserve uso para mensagens de produção.
- Eventos: usar `emitirEventoInterno` / `adicionarListener` em `src/serverEvents.ts` para comunicação intra-processo; socket.io via `req.io` para comunicação com clientes.

## Padrões para alterações seguras

- Evite alterar a assinatura pública dos endpoints sem atualizar `src/routes.ts` e controlar compatibilidade.
- Ao tocar em queries SQL, preserve placeholders (`?`) e parâmetros como arrays (ex: `[param]`). Use `ResultSetHeader` quando fizer INSERT/UPDATE para verificar `affectedRows`.
- Para adicionar um novo jogo: criar controller em `src/controllers/<slug>/...`, expor `get` e `spin` (padrão dos controllers existentes), e registrar rotas em `src/routes.ts` seguindo os exemplos (p.ex. `routes.post('/game-api/<slug>/v2/Spin', controller.spin)`).

## Comandos úteis

- Instalar dependências: use o gerenciador do projeto (npm):

```bash
npm install
```

- Desenvolvimento com reload: `npm run dev` (executa `ts-node-dev --respawn --transpile-only src/index.ts`).
- Build: `npm run build` (gera `dist/`).
- Iniciar produção (após build): `npm start` (executa `node dist/indexprod.js`).

Observação: variáveis de ambiente são carregadas por `dotenv`. Verifique `process.env.PORT` e `agent`/DB config em `src/database/index.ts`.

## Integrações e pontos externos

- Banco: MySQL (`mysql2`). Ver `src/database/index.ts` para configuração do pool.
- Redis/Jobs: dependências no package.json indicam uso potencial de Redis, Bull e conectores (ver `src/functions` e `src/logger` para usos específicos). Se for alterar integrações, verifique imports desses módulos.
- Chamadas externas: `axios` é usado por `apicontroller.callbackgame` para postar callbacks em `agent.callbackurl`.

## Exemplos concretos (trechos a seguir ajudam decisões)

- Validação de agente em endpoints: `await apifunctions.getagentbyagentToken(agentToken)` — 0 rows -> respondem com erro JSON (padrão replicado em `getagent`, `attagent`, `launchgame`).
- Criação de usuário: `apifunctions.createuser(...)` retorna `affectedRows` — verifique antes de retornar sucesso ao cliente.

## Restrições e limitações observadas

- Nenhum README de projeto: escreva alterações de alto nível diretamente em `.github/copilot-instructions.md` e peça confirmação.
- Não há testes automatizados detectáveis. Ao alterar lógica crítica (pagamentos/consultas), escreva uma suíte de testes pequena e documente como executar.

## Quando pedir mais contexto

- Se precisar de credenciais, variáveis de ambiente, ou acesso ao banco, solicite um .env de exemplo com nomes de variáveis e um dump seguro (não pedir segredos diretamente).
- Para novos endpoints de jogos, peça o formato exato esperado pelo cliente (ex: parâmetros do body e nomes de campo).

## Perguntas que devo fazer ao autor

- Onde preferir armazenar o mapeamento game_code (arquivo, DB ou config)?
- Há um .env.example preferido (não encontrado no repo)?

Por favor, reveja este arquivo e diga se quer que eu inclua exemplos de .env, trechos de SQL de criação de tabelas, ou um README mínimo.
