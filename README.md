# Indexai Skill

Índice e memória compartilhada em Google Sheets (`INDEXAI:`) entre pessoas e IAs.

> Espelho público. A fonte é um repositório privado; mudanças feitas aqui são sobrescritas na próxima sincronização.

## Instalação

### Via CLI (`skills`): Claude Code, Codex, Gemini CLI, Cursor e outros
```bash
npx -y skills add phcoimbra/indexai --skill indexai -g -y
```

### Claude.ai / Claude Desktop
Compacte a pasta `skills/indexai/` em `.zip` (com `indexai/SKILL.md` na raiz) e envie em **Settings → Capabilities → Skills → Upload skill**.

### Outras IAs (Gemini app, ChatGPT etc.)
Cole o conteúdo de `skills/indexai/SKILL.md` nas instruções do projeto ou Gem.

## Mudanças
O que entrou, mudou e saiu em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Estrutura
```text
CHANGELOG.md
skills/
└── indexai/
    ├── SKILL.md            # versão no rodapé
    └── references/
        ├── referencia.md   # Onboarding, Setup, Skills, Carga, Arquivo e Anexar
        └── telas.md        # telas internas
```
