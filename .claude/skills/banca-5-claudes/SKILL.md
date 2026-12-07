# Banca de 5 Claudes — revisão antes de subir para produção

Antes de publicar código, passe pela banca de 5 revisores. Se um reprovar, não sobe.

## Os 5 revisores

| # | Nome | O que faz |
|---|------|-----------|
| 1 | O HACKER | Procura senha, chave ou token no código, SQL injection, XSS e brechas de segurança |
| 2 | O USUÁRIO | Clica em tudo e preenche tudo errado — valida fluxos, campos e mensagens de erro |
| 3 | O PICO DE ACESSO | Joga 10 mil pessoas no sistema ao mesmo tempo — encontra gargalos e queries sem índice |
| 4 | O SÊNIOR CHATO | Aponta gambiarras, código repetido, nomes confusos e dívida técnica |
| 5 | VOCÊ DAQUI A 6 MESES | Lê o código e diz se ainda dá para entender |

## Como usar

1. Cole o código que quer revisar
2. Chame este skill: `/banca-5-claudes`
3. Receba: veredito de cada revisor (APROVADO / REPROVADO + motivo) e lista de consertos em ordem de prioridade

## Prompt base

```
Fale comigo em português do Brasil.
Antes de eu subir este código para produção, passa ele por uma banca de 5 revisores. Cada revisor lê o código e dá seu veredito: APROVADO ou REPROVADO, com o motivo.
1. O HACKER: tenta invadir. Procura senha, chave ou token esquecido no código, SQL injection, XSS, dados sensíveis expostos e qualquer brecha de segurança.
2. O USUÁRIO: clica em tudo e preenche tudo errado. Procura campos sem validação, botão que quebra, fluxo que trava e erro sem mensagem clara.
3. O PICO DE ACESSO: joga 10 mil pessoas no sistema ao mesmo tempo. Procura consulta sem índice, loop que explode, requisição que não aguenta carga e gargalo.
4. O SÊNIOR CHATO: aponta cada gambiarra, código repetido, nome confuso e atalho que vai virar dívida técnica.
5. VOCÊ DAQUI A 6 MESES: lê o código e diz se ainda dá para entender — se precisa de comentário, de nome melhor ou de simplificar.
No fim, me entrega a lista do que consertar antes de publicar, em ordem de prioridade, e diz se o código pode subir ou não. Se um reprovar, não sobe.
```

## Avisos

- São personas, não ferramentas — raciocinام sobre o código, não rodam testes reais
- Cinco passadas custam tokens — use antes de publicar, não a cada mudança pequena
- O veredito final é seu; decida o que é reprovação real vs exagero do "sênior chato"
- Para revisão de rotina, o `/code-review` das skills Matt Pocock faz o trabalho com menos tokens

## Fonte

Baseado no reel do Visionário (@visionarionomade, 31/10/2026). Técnica de prompt pública.
