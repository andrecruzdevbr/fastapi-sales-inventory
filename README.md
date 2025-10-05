# n8n-telegram-automation

Automação no Telegram utilizando n8n. Este repositório organiza os fluxos (workflows) e orienta como importar, configurar e executar.

## Objetivo
- Centralizar e versionar os workflows do n8n usados para automações no Telegram.
- Facilitar manutenção, auditoria e reuso entre ambientes.

## Estrutura do projeto
`
.
├─ workflows/        # JSONs exportados do n8n
├─ LICENSE           # Licença do projeto (MIT)
├─ README.md         # Este guia
└─ .gitignore        # Boas práticas para não versionar segredos/temporários
`

- Coloque os arquivos exportados do n8n na pasta workflows/.
- Evite subir .env e dados sensíveis — estão bloqueados no .gitignore.

## Pré-requisitos
- Conta e instância do n8n (Cloud ou Self-hosted).
- Acesso ao bot do Telegram (token do BotFather).
- Git instalado e acesso ao GitHub.

## Importando workflows no n8n
1. Exporte do n8n (no fluxo desejado):
   - Abra o workflow > Menu (três pontos) > Export.
2. Para importar neste projeto:
   - Salve o arquivo .json exportado em workflows/ (ex.: workflows/telegram-notify.json).
3. Para importar no n8n a partir deste repositório:
   - No n8n, crie um novo workflow > Menu (três pontos) > Import > cole o conteúdo do .json ou selecione o arquivo.

## Variáveis de ambiente (exemplo)
Defina variáveis através do painel do n8n ou de um .env local (não commitar):
`
TELEGRAM_BOT_TOKEN=<seu_token_botfather>
TELEGRAM_CHAT_ID=<chat_id_destino>
N8N_ENCRYPTION_KEY=<opcional_para_selfhost>
`

Use nós do n8n que referenciem essas variáveis, por exemplo: {{.TELEGRAM_BOT_TOKEN}}.

## Boas práticas
- Não commitar segredos (tokens, chaves, cookies).
- Versione apenas os .json dos workflows, com nomes claros e datados se necessário.
- Documente cada workflow no cabeçalho (descrição no próprio n8n) e aqui no README se for relevante.

## Fluxo de trabalho sugerido (Git)
`ash
# Criar branch de feature
git checkout -b feat/nome-da-feature

# Adicionar novos workflows ou atualizações
git add workflows/*.json
git commit -m "feat: adiciona workflow X"

# Atualizar branch remoto
git push -u origin feat/nome-da-feature

# Abrir Pull Request no GitHub
`

## Execução local (self-hosted opcional)
Se você utiliza Docker:
`ash
docker compose up -d
# Acesse o n8n em http://localhost:5678
`
- Garanta que seu docker-compose.yml contenha volumes persistentes e que variáveis sensíveis sejam passadas via .env (não versionado).

## Licença
Este projeto está licenciado sob a licença MIT — veja LICENSE para detalhes.
