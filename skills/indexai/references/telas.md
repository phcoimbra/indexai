# Indexai: telas internas

Detalhe das telas abertas por `p`, `s`, `t`, `u`, `c`, `*` e `?`. Ler só ao abrir uma delas. Barra comum (`<`, `.`, `!`) como no SKILL.md; rótulos no idioma da pessoa.

- **Projetos (`p`):** `0` voltar, `1` novo, `2…` os projetos por `last_updated_utc` (mais recente primeiro): nome, status, última atualização, tarefas em doing. `archived` e `removed` não aparecem; no fim, se houver, uma linha `N arquivados ou removidos: diga "mostrar"`. Carregar por número ou por nome. Não há "vazio": sessão sem projeto é `/indexai core`.
- **Skills (`s`):** linhas da `Skills_Matrix`: nome, `canonical_version`, `tier` (hot ou cold), `body_tokens` e se está desatualizada (versão da IA diferente da canônica). Desatualizadas entram nos Alertas.
- **Tarefas (`t`):** colunas por status de `Config.task_statuses`, doing primeiro; cada item com owner e deadline. Carregar tarefa: ver Tarefas no SKILL.md.
- **Updates (`u`):** novidades por projeto (id maior que o "lido até" do agente, sem as próprias), com resumo de relevância ≥ 2. Ao ler, atualizar o "lido até".
- **Configurações (`c`):** variáveis da Config com o valor atual e como trocar (`username`, `read_cap_chars`, `save_mode`, `token_saving`, `usage_alert`, `compact_mode`, `task_statuses`, `language`, `timezone`, `task_sink`); Roles (mesma regra de `0` e `1` da tela Projetos); Conectores (aba Connectors, com a conta de cada um); Usuários, só quando houver 2 ou mais.
- **Todas (`*`):** todas as sessões, com username sempre, paginadas com `>` e `<`.
- **Ajuda (`?`):** lista dos comandos, dos modos (`-pull`, `-push`, `-sync`, `-info`) e dos atalhos, com `/indexai off`.

Telas só leem; qualquer gravação segue as regras de Gravar do SKILL.md.
