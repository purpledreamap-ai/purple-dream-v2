<!-- Copilot Instructions for purple-dream-v2 -->
# Instruções rápidas para agentes de código (AI)


Resumo curto
- Estado atual: repositório mínimo com apenas `README.md`.
- Objetivo deste arquivo: dar instruções práticas e detectáveis para AIs começarem a trabalhar assim que código/manifestos forem adicionados.

Prioridade inicial (o que o agente deve fazer primeiro)
- Procurar manifests de build: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `requirements.txt`, `poetry.lock`.
- Procurar infra/CI: `Dockerfile`, `docker-compose.yml`, `Makefile`, `.github/workflows/**`.
- Procurar código: `src/`, `cmd/`, `app/`, `services/`, `api/`.

Como detectar a arquitetura "big picture"
- Abra e rastreie contratos/entradas: arquivos em `src/` ou `api/` tipicamente mostram boundaries.
- Procure por clientes/serviços separados (ex.: pastas `client/` vs `server/`) e por configuração de comunicação (env vars, URLs em `.env`, `config/*.yaml`).
- Exemplos no repo: atualmente só há [README.md](README.md#L1-L1); quando houver, cite os arquivos de manifesto encontrados.

Fluxos de desenvolvedor (comandos detectáveis)
- Node.js: `npm ci` / `npm test` se `package.json` com `scripts`.
- Python: criar venv e `pip install -r requirements.txt` + `pytest -q` se `tests/` existir.
- Go/Rust: `go test ./...` / `cargo test` conforme `go.mod` / `Cargo.toml`.
- Docker: construir e executar imagens quando `Dockerfile` estiver presente.

Padrões e convenções detectáveis deste repositório
- Hoje: nenhuma convenção de linguagem imposta — trate o repositório como vazio e siga heurísticas acima.
- Mesclagem de instruções: sempre preserve seções humanas e adicione `<!-- Merged by AI -->` com as mudanças claras.

Integrações e pontos externos (como descobrir)
- Procure referências a serviços externos em `config`, `env`, `secrets`, ou `Makefile`.
- Busque strings como `SENTRY_`, `DATABASE_URL`, `REDIS_`, `GITHUB_*`, `API_KEY` para localizar integrações.

Diretivas práticas para agentes (passo-a-passo)
1. Fazer scan automático dos arquivos listados em "Prioridade inicial".
2. Ler `README.md` e qualquer `CONTRIBUTING.md` / `docs/` para contexto humano.
3. Se encontrar manifests, executar os comandos de build/test detectáveis em ambiente isolado e reportar erros com stack traces.
4. Ao alterar arquivos, criar PR que inclua uma nota curta: objetivo + comandos para reproduzir localmente.

Mesclagem de conteúdo existente
- Se este arquivo já existir, mantenha o conteúdo original e adicione uma seção marcada `<!-- Merged by AI -->` com a justificativa das mudanças e exemplos concretos.

Exemplos curtíssimos (use para guiar implementações reais)
- "Se `package.json` existir e `scripts.test` contiver `jest`, execute `npm ci && npm test` e capture saída".
- "Se `Dockerfile` existir, rode `docker build -t local:test .` e `docker run --rm local:test` para verificar startup".

Observação final
- Este repositório está vazio no momento — peça ao mantenedor as chaves/URLs ou um clone do projeto real se houver problema em puxar recursos externos (ex.: 'gen-lang-client-0488365539').

<!-- Merged by AI -->
Alterado em 2025-12-28: tornar instruções mais acionáveis para agentes, com passos detectáveis e exemplos.

Fim — envie feedback sobre seções incompletas ou integrações faltantes.
