# Mudanças

O que entrou, mudou e saiu em cada versão, da mais nova para a mais antiga. As datas são as da subida no GitHub, no horário de Brasília.

As notas até a 3.0.0-rc.21 foram escritas em 24/12/2026, comparando os arquivos de cada versão. Daqui para a frente, toda subida leva a sua nota.

## Política de privacidade da Torre - 2026-12-25

### Entrou
- `privacidade-torre.md`: política de privacidade da extensão do Chrome Indexai Torre. A extensão ainda não está na Chrome Web Store.

## [3.0.0-rc.21] - 2026-12-24

### Entrou
- Regra para dois agentes gravando ao mesmo tempo: reler antes de gravar, mostrar os dois lados se algo mudou e corrigir id repetido.
- Colunas `actions`, `particularities` e `preferred_agent` na aba Roles.
- Colunas `role`, `executor` e `question` no Backlog, para dizer quem executa e o que falta perguntar.

### Mudou
- Quem pode gravar depende de haver uma pessoa na conversa, não de qual IA é. Em conversa, todo agente da lista `writer_agent` grava igual. Em tarefa agendada, decisão e tarefa entram só como proposta.
- `Config.writer_agent` virou lista. O padrão passou de `claude` para `claude, gemini`.

### Saiu
- A regra em que só o Claude gravava decisões e tarefas.

### O que você precisa fazer
- Na Config, pôr em `writer_agent` os agentes que podem gravar direto.
- Acrescentar as três colunas novas em Roles e, se usar Backlog, as três dele.

## [3.0.0-rc.20] - 2026-12-23

### Entrou
- Bloco de abertura no Painel (`B1:G1`): itens que importam, última sessão e versão oficial em células curtas.

### Mudou
- A tela inicial lê só esse bloco, em no máximo duas rodadas. Antes lia `Painel!A1:A5`, que continua como reserva se o bloco faltar.

### O que você precisa fazer
- Pôr as fórmulas de `Painel!B1:G1`, que estão em `references/referencia.md`. Sem elas a skill funciona, mas abre mais devagar.

## [3.0.0-rc.19] - 2026-12-23

As versões rc.17 e rc.18 não subiram para o GitHub.

### Entrou
- `/indexai off` (ou `sair`), que desliga a skill na conversa.
- Linha do início em toda resposta: id da sessão, número da mensagem e quanto falta salvar.
- Tarefa em dois lugares: no Indexai e no aplicativo de tarefas.
- Pergunta de uma linha quando a conversa parece ter gerado uma tarefa. Só grava com o sim.
- Motivo obrigatório em todo registro. Se a pessoa não disse o motivo, o registro avisa.
- Sigla de 3 letras por projeto e código próprio para itens novos do Backlog, como `BIND0142`.
- Status `archived` e `removed` para projetos, que ficam escondidos das telas.
- Aviso na verificação agendada, no máximo um por dia, para tarefa vencida, proposta esperando ou projeto parado há 7 dias.

### Mudou
- Depois de chamada, a skill fica ligada até `/indexai off`.
- Prazo de tarefa é opcional e passa a ser gravado como data de verdade. Como texto, a tarefa vencida não aparecia.
- Arquivos do projeto ficam em `files/`. A pasta antiga `artefatos/` ainda é lida.
- Planilha nova nasce vazia, sem dados de exemplo, e a abertura guia até o primeiro projeto.
- Na ficha do projeto, grava-se célula por célula, para não apagar as fórmulas.

### Saiu
- Aviso de versão quando a instalada é mais nova que a oficial.
- Dados de exemplo inventados.

### O que você precisa fazer
- Acrescentar a coluna `code` (Q) em Projects e `author` (J) em Sessions, e atualizar as fórmulas de Sessions e Painel.

## [3.0.0-rc.16] - 2026-12-22

Não saiu sozinha no repositório público: chegou lá junto com a rc.19. A versão rc.15 não subiu para o GitHub.

### Entrou
- Links diretos para a linha do item na planilha.
- Fala normal no lugar de comandos: "salva isso", "o que o Gemini fez?".
- Oferta de salvar, uma vez por conversa.

### Mudou
- A abertura passou a ter três linhas: o que importa, onde parou e três escolhas.
- A tela antiga, com todos os comandos, agora abre com `/indexai menu`.

### Saiu
- Contagem de subir e baixar, versão e ids de evento na tela inicial. Continuam no menu e no `-info`.

### O que você precisa fazer
- Pôr a fórmula de `Painel!A16`, que dá os links.

## [3.0.0-rc.14] - 2026-12-21

### Entrou
- Escritor único: `Config.writer_agent` diz qual agente grava decisões e tarefas. Os outros deixam proposta. A rc.21 mudou essa regra.

### Mudou
- O id da sessão é sempre em UTC, igual em toda IA. A tela mostra a hora no fuso da pessoa.
- Junta as duas partes da rc.13, feitas em separado.

### O que você precisa fazer
- Acrescentar `writer_agent` na Config.

## [3.0.0-rc.13] - 2026-12-20

Não saiu sozinha no repositório público: chegou lá junto com a rc.14.

### Entrou
- Aba Erros, com o que falhou em cada sessão ou tarefa agendada (`bloqueante`, `parcial` ou `resolvido`).
- Erros por e-mail, para agentes que não escrevem na planilha.
- Coluna `msg_ref` em Events e o estado de cada sessão: aberta, pausada após 3 dias, tudo salvo ou com algo a salvar.

### O que você precisa fazer
- Criar a aba Erros e a coluna `msg_ref` (AA) em Events.

## [3.0.0-rc.12] - 2026-12-14

### Mudou
- Colunas das abas Sinais e Temas em inglês. Os valores de Sinais também. Linhas antigas em português continuam valendo.

### O que você precisa fazer
- Trocar o bloco nas tarefas agendadas que já usavam `/indexai anexar`.

## [3.0.0-rc.11] - 2026-12-13

### Mudou
- Nos textos da skill, "cursor" virou "lido até".

## [3.0.0-rc.10] - 2026-12-13

### Mudou
- Voltar é imediato: usa o que já está na sessão, sem ler a planilha de novo.
- Comandos aceitam hífens e travessões soltos, como `- - save` e `—save`.

## [3.0.0-rc.9] - 2026-12-12

### Mudou
- Comandos ignoram maiúsculas, espaços repetidos e até dois hífens. `save` também vale como `salvar`.

## [3.0.0-rc.8] - 2026-12-12

### Saiu
- Citações a documentos internos de especificação.

## [3.0.0-rc.7] - 2026-12-12

### Entrou
- Modelo do bloco de `/indexai anexar` e a descrição das abas Sinais e Temas, em `references/referencia.md`.

### Saiu
- Os documentos internos de especificação deixaram de ir no pacote.

### O que você precisa fazer
- Criar as abas Sinais e Temas, se for registrar tarefas agendadas.

## [3.0.0-rc.6] - 2026-12-11

### Entrou
- `/indexai anexar`: prepara uma tarefa agendada para registrar no Indexai, sem mexer no pedido original.

## [3.0.0-rc.5] - 2026-12-11

### Mudou
- O repositório oficial passou a ser `phcoimbra/indexai`. Antes era `phcoimbra/indexai-skill`.

### O que você precisa fazer
- Instalar pelo endereço novo: `npx -y skills add phcoimbra/indexai --skill indexai -g -y`.

## [3.0.0-rc.4] - 2026-12-11

### Entrou
- Montagem completa da planilha: cabeçalhos de cada aba, Roles, Connectors e valores iniciais da Config.

### Mudou
- As fórmulas leem Events até o fim, e o Painel lista conflitos e propostas um por um.

### Saiu
- O limite de 5.000 linhas e o alerta às 4.500.

## [3.0.0-rc.3] - 2026-12-11

Não saiu sozinha no repositório público: chegou lá junto com a rc.4.

### Entrou
- `/indexai update`: compara a versão instalada com a oficial e mostra como atualizar.

### Mudou
- As tarefas até amanhã incluem as que estão a fazer, em andamento e pausadas.
- O `-info` mostra `não lido` quando ainda não leu a planilha, em vez de inventar.
- A comparação de versões entende as versões de teste (`rc`).
- As fórmulas passaram a ler até 5.000 linhas de Events. Antes, 1.000.

## [3.0.0-rc.2] - 2026-12-11

Não saiu sozinha no repositório público: chegou lá junto com a rc.4.

### Entrou
- Documentos de especificação no pacote. Saíram na rc.7.

## [3.0.0-rc] - 2026-12-11

### Entrou
- Primeira versão no GitHub: `SKILL.md`, `references/referencia.md` e `references/telas.md`.

