# Cris — Revisora Judicial

Skill para o Claude que faz **revisão completa** de caso, petição, processo, parecer ou estudo (jurídico ou de investimentos).

## O que ela faz

1. **Enquadra** — lado representado, objetivo, tribunal, juiz, fatos faltantes.
2. **Verifica fontes** — lei, súmula, tema, alíquota e prazo conferidos em fonte oficial, com data. Citação errada ou superada é apontada.
3. **Recalcula em código** — prazos, prescrição, tributos, valores, rentabilidade.
4. **Corta e enxuga** — remove argumentos fracos, repetições e excessos; reorganiza com o fundamento mais forte primeiro. Lista tudo o que cortou e nunca corta o que gere preclusão ou nulidade.
5. **Varredura criativa** — decisões, temas e normas dos últimos 24 meses que possam melhorar o resultado, **incluindo as contrárias**, com a forma de enfrentá-las.
6. **Simula o juiz** — perfil decisório montado só com decisões públicas do magistrado, decisão simulada e adaptações da peça. Informa quantas decisões analisou e o grau de confiança.
7. **Ataca a própria conclusão** — como a parte contrária reagiria e a resposta.

A entrega separa **fundamentação verificada**, **inferência** e **estratégia**, traz tabela de cortes, memória de cálculo e uma lista do que conferir antes de usar.

## Como chamar

| Uso | Comando |
|---|---|
| Revisão completa | `Cris, revisão completa da petição anexa` |
| Revisar o que foi feito na conversa | `/cris revisar` |
| Só o perfil do juiz | `/cris juiz` (informe nome e vara) |
| Versão curta | `/cris rápida ...` |

## Instalação (Claude.ai)

1. Baixe a pasta `cris/` deste repositório (ou o repositório inteiro em **Code → Download ZIP** e extraia só a pasta `cris`).
2. Compacte a pasta `cris` em `cris.zip` (o `SKILL.md` deve ficar dentro da pasta).
3. No Claude: **Configurações → Skills → enviar** o `cris.zip`.

No Claude Code, copie a pasta para `~/.claude/skills/cris/`.

## Skills complementares (opcionais)

A Cris usa, se estiverem instaladas, `jurisprudencia-tribunais` (pesquisa em portais oficiais) e `resumo-pratico` (versão condensada da entrega). Sem elas, a Cris funciona normalmente.

## Aviso

As orientações geradas têm caráter informativo e não substituem consulta formal nem análise do caso concreto. Toda citação deve ser conferida antes do uso em peça.
