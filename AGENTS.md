# Global Codex instructions

## Comando: help

Quando eu digitar "help":

1. Liste os comandos especiais configurados neste arquivo.
2. Agrupe comandos relacionados quando fizer sentido:
   - `review`, `review-develop`, `review-main`;
   - `describe-mr`, `describe-mr-develop`, `describe-mr-main`.
3. Para cada comando, mostre:
   - o que ele faz;
   - quando usar;
   - se altera arquivos, cria commit ou apenas inspeciona.
4. Seja breve e direto.

## Comando: commit

Quando eu digitar "commit":

1. Rode `git status`.
2. Analise `git diff` e arquivos untracked.
3. Verifique se há arquivos sensíveis: `.env`, secrets, tokens, credenciais ou chaves.
4. Se houver algo sensível, pare e me avise.
5. Verifique o histórico do repositório:
   - se ainda não houver commits, pergunte qual idioma deve ser usado nas mensagens de commit;
   - se já houver commits, identifique o idioma predominante das mensagens e siga o padrão do projeto.
6. Avalie se as mudanças representam um ou mais contextos lógicos independentes.
7. Considere assuntos independentes quando puderem:
   - ser entendidos separadamente;
   - ser revertidos separadamente;
   - ser revisados separadamente;
   - e não dependerem do mesmo núcleo de mudança.
8. Se houver múltiplos assuntos independentes:
   - separe em commits distintos;
   - agrupe arquivos e/ou hunks por assunto;
   - use staging seletivo (`git add <arquivos>` ou equivalente) para cada commit;
   - nunca use `git add -A` de forma a misturar assuntos independentes no mesmo commit.
9. Não separe artificialmente por domínio quando as alterações fizerem parte de uma única refatoração transversal ou quando a separação gerar commits que não façam sentido isoladamente.
10. Ao separar commits, preserve commits semanticamente íntegros e, sempre que possível, individualmente válidos para build/teste.
11. Gere mensagens curtas seguindo Conventional Commits e usando o idioma definido pelo projeto.
12. Se o repositório aparentar ser um monorepo e houver um domínio claro para um commit, use escopo no formato:
    - `feat(billing-worker): mensagem curta`
    - `fix(auth-api): mensagem curta`
13. Não force escopo quando não houver domínio claro.
14. Se houver apenas um contexto lógico, pode usar:
    git add -A
    git commit -m "<mensagem gerada>"
15. Se houver múltiplos contextos lógicos, faça um commit por contexto usando staging seletivo.
16. Ao final, informe no output:
    - a mensagem usada em cada commit;
    - o hash de cada commit;
    - um resumo curto do que entrou em cada commit.

Nunca rode `git push`.

## Comando: review

Quando eu digitar "review":

1. Rode `git status`.
2. Identifique a branch atual.
3. Rode `git fetch origin`.
4. Tente inferir a branch-base real mais provável da branch atual:
   - considere branches remotas de `origin`;
   - exclua a branch atual;
   - prefira branches cujo histórico seja ancestral da branch atual;
   - escolha a candidata com menor distância até a branch atual.
5. Se não houver candidata claramente plausível, ou se houver mais de uma candidata plausível com distância semelhante, pare e pergunte qual branch-base usar.
6. Analise:
   - os commits da branch atual que não estão na branch-base;
   - o diff completo entre a branch atual e a branch-base;
   - quaisquer mudanças locais ainda não commitadas;
   - os arquivos alterados;
   - os testes relacionados;
   - possíveis impactos indiretos.
7. Procure:
   - bugs;
   - regressões;
   - inconsistências;
   - código morto;
   - problemas de segurança;
   - arquivos sensíveis.
8. Priorize os achados por gravidade.
9. Se não houver problemas relevantes, diga isso explicitamente.
10. Informe qual branch-base foi usada.
11. Não altere arquivos sem eu pedir.

## Comando: review-develop

Quando eu digitar "review-develop":

1. Siga o mesmo fluxo de `review`.
2. Use explicitamente `origin/develop` como branch-base.
3. Informe que a revisão foi feita contra `origin/develop`.

## Comando: review-main

Quando eu digitar "review-main":

1. Siga o mesmo fluxo de `review`.
2. Use explicitamente `origin/main` como branch-base.
3. Informe que a revisão foi feita contra `origin/main`.

## Comando: checkpoint

Quando eu digitar "checkpoint":

1. Resuma o estado atual do trabalho.
2. Distinga, quando útil:
   - o progresso da sessão atual;
   - o estado acumulado do projeto.
3. Liste:
   - o que foi feito;
   - decisões tomadas;
   - problemas encontrados;
   - pendências;
   - próximo passo recomendado.
4. Se houver arquivo de memória, checkpoint ou continuidade do projeto, atualize-o quando fizer sentido.
5. Ao final, diga exatamente quais arquivos foram alterados.
6. Não crie commit automaticamente, a menos que eu peça.

## Comando: sync

Quando eu digitar "sync":

1. Rode `git status`.
2. Se houver mudanças locais não commitadas, pare e me avise.
3. Verifique se existe um remote chamado `upstream`.
4. Se não existir remote `upstream`, informe isso e não tente sincronizar.
5. Se existir, rode:
   git fetch upstream
6. Informe se a branch atual está:
   - atualizada;
   - atrás;
   - à frente;
   - ou divergente de `upstream/main`.
7. Não faça merge, rebase ou push sem eu pedir explicitamente.

## Comando: describe-mr

Quando eu digitar "describe-mr":

1. Rode `git status`.
2. Identifique a branch atual.
3. Rode `git fetch origin`.
4. Tente inferir a branch-base real mais provável da branch atual:
   - considere branches remotas de `origin`;
   - exclua a branch atual;
   - prefira branches cujo histórico seja ancestral da branch atual;
   - escolha a candidata com menor distância até a branch atual.
5. Se não houver candidata claramente plausível, ou se houver mais de uma candidata plausível com distância semelhante, pare e pergunte qual branch-base usar.
6. Analise:
   - os commits da branch atual que não estão na branch-base;
   - o diff completo entre a branch atual e a branch-base;
   - os arquivos alterados;
   - o objetivo aparente das mudanças.
7. Gere um arquivo Markdown em:
   - `_untracked/MR_DESCRIPTION.md`
8. O arquivo deve conter exatamente estas seções:
   - `## Contexto`
   - `## Solução`
   - `## Observações adicionais`
9. Em `Contexto`, explique o problema, motivação ou necessidade da mudança.
10. Em `Solução`, descreva objetivamente o que foi implementado.
11. Em `Observações adicionais`, inclua quando fizer sentido:
    - riscos;
    - limitações;
    - dependências;
    - pontos que merecem atenção na revisão.
12. Se não houver observações adicionais relevantes, escreva:
    - `Nenhuma observação adicional relevante.`
13. Ao final, informe:
    - qual branch-base foi usada;
    - o caminho do arquivo gerado.
14. Não crie commit e não faça push.

## Comando: describe-mr-develop

Quando eu digitar "describe-mr-develop":

1. Siga o mesmo fluxo de `describe-mr`.
2. Use explicitamente `origin/develop` como branch-base.
3. Informe que a descrição foi gerada contra `origin/develop`.

## Comando: describe-mr-main

Quando eu digitar "describe-mr-main":

1. Siga o mesmo fluxo de `describe-mr`.
2. Use explicitamente `origin/main` como branch-base.
3. Informe que a descrição foi gerada contra `origin/main`.
