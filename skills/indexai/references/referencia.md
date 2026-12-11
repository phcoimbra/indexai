# Indexai — referência (ler só sob demanda)

## Onboarding
Uma pergunta por vez, numerada: planilha (ou criar) → projeto (ou novo: id em minúsculas sem acento, com objetivo) → registrar este chat (até 15 eventos, com ok; avisar que o começo de chat longo pode ter sido resumido) → aviso (ao abrir, horário ou ambos; horário cria tarefa agendada) → linha `test` lida de volta → resumo em 5 linhas com link.

## Setup (locale pt_BR: `;` separa argumentos e `\` separa colunas em `{}`)
Criar Projects, Events, Agents, Skills_Matrix, Config, Sessions e Painel (Painel como primeira aba), a pasta INDEXAI/ e a proteção `indexai: linhas gravadas` em Events. Sessions e Painel com proteção só de aviso.

Projects:
- G2 `=IF(H2=0; ""; INDEX(FILTER(Events!C$2:C$1000; Events!B$2:B$1000=A2); H2))`
- H2 `=COUNTIF(Events!B:B; A2)`
- M2 `=SUMPRODUCT((Events!B$2:B$1000=A2)*(Events!U$2:U$1000<>"")*(COUNTIFS(Events!U$2:U$1000; Events!U$2:U$1000; Events!B$2:B$1000; A2)>1))`

Sessions (A1:I1 = id, project_id, timestamp_utc, agent_id, chat_title, summary, session_id, status, ref) e A2:
`=IFERROR(SORT(FILTER({Events!A2:A1000\Events!B2:B1000\ARRAYFORMULA(IF(ISNUMBER(Events!C2:C1000); TEXT(Events!C2:C1000; "yyyy-mm-dd hh:mm")&"Z"; Events!C2:C1000))\Events!E2:E1000\Events!F2:F1000\Events!H2:H1000\Events!S2:S1000\Events!T2:T1000\Events!W2:W1000}; ((Events!G2:G1000="session")+(Events!G2:G1000="sessao"))*ISNA(MATCH(Events!A2:A1000; Events!U2:U1000; 0))); 3; FALSE); "sem sessões")`

Painel:
- A1 `="Projetos: "&TEXTJOIN(" · "; TRUE; MAP(FILTER(Projects!A2:A; Projects!A2:A<>""); LAMBDA(p; p&" "&COUNTIF(Events!B2:B1000; p)&" ev, último "&IFERROR(INDEX(SORT(FILTER(Events!A2:A1000; Events!B2:B1000=p); 1; FALSE); 1); "—"))))`
- A2 `="Cursores: "&TEXTJOIN(" | "; TRUE; FILTER(Agents!A2:A&"="&Agents!I2:I; Agents!I2:I<>""))`
- A3 `="Conflitos: "&SUM(Projects!M2:M)&" · Propostas: "&IFERROR(TEXTJOIN(", "; TRUE; FILTER(Events!A2:A1000; (Events!T2:T1000="proposal")+(Events!T2:T1000="proposta"); ISNA(MATCH(Events!A2:A1000; Events!U2:U1000; 0)))); "nenhuma")`
- A4 `=ARRAYFORMULA("Tarefas até amanhã:"&CHAR(10)&IFERROR(TEXTJOIN(CHAR(10); TRUE; FILTER("- "&Events!A2:A1000&": "&LEFT(Events!H2:H1000; 90)&" ("&IF(ISNUMBER(Events!P2:P1000); TEXT(Events!P2:P1000; "yyyy-mm-dd"); Events!P2:P1000)&")"; (Events!G2:G1000="task")+(Events!G2:G1000="pendencia"); (Events!T2:T1000="open")+(Events!T2:T1000="aberto"); ISNA(MATCH(Events!A2:A1000; Events!U2:U1000; 0)); IF(ISNUMBER(Events!P2:P1000); Events!P2:P1000; IFERROR(DATEVALUE(Events!P2:P1000); 99999))<=TODAY()+1)); "nenhuma"))`
- A5 `="Sessões:"&CHAR(10)&IFERROR(TEXTJOIN(CHAR(10); TRUE; ARRAYFORMULA(IF(Sessions!A2:A6=""; ""; "["&Sessions!B2:B6&" · "&Sessions!D2:D6&"] "&Sessions!E2:E6&" — "&Sessions!H2:H6&" ("&LEFT(Sessions!C2:C6; 10)&"): "&LEFT(Sessions!F2:F6; 140)))); "nenhuma")`

Gerar bloco para colar nas outras IAs e pedir uma linha `test` de cada.

## Skills
Mostrar só o que diverge. Atualizar só a coluna da própria IA, com a versão do rodapé do SKILL.md. Versão nova: salvar em `main/skills/<id>/`, atualizar a linha, gravar decisão. Ninguém instala skill em outra IA. Skill duplicada → `remover`.

## Carga e arquivo
Carga: até 50 linhas propostas a partir de pasta, links ou chats; grava após ok, só resumo e link. Arquivo (> 300 linhas): fechadas há mais de 90 dias vão para `Events_archive`, conferindo a cópia; tarefas abertas, decisões em vigor e fechamentos ficam.
