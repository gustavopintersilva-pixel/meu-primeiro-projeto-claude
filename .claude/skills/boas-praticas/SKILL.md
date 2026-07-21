---
name: boas-praticas
description: Aplica as boas práticas de código deste projeto (nomes, tamanho de função, tratamento de erro, testes, commits). Use ao escrever código novo, revisar código existente ou antes de commitar.
---

# Boas práticas

Siga estas regras ao escrever ou revisar código neste projeto.

## Nomes

- Nomes descritivos e por extenso: `usuarioAtivo`, não `ua` nem `flag1`.
- Booleanos começam com `is`/`has`/`should`: `isValido`, `hasPermissao`.
- Funções são verbos: `calcularTotal()`, não `total()`.
- Mantenha o idioma consistente com o resto do arquivo — não misture português e inglês no mesmo módulo.

## Funções

- Uma função faz uma coisa só. Se precisa de "e" para descrever, divida.
- Máximo ~30 linhas. Acima disso, extraia partes com nome próprio.
- Máximo ~3 parâmetros. Mais que isso, passe um objeto.
- Retorne cedo (early return) em vez de aninhar `if`s.

## Tratamento de erro

- Nunca engula exceção em silêncio (`catch {}` vazio).
- Capture o erro específico que você sabe tratar; deixe o resto subir.
- Mensagem de erro diz o que falhou e com quais dados, não só "erro".
- Valide entrada na borda do sistema (input do usuário, resposta de API), não em todo lugar.

## Comentários

- Comente o **porquê**, não o **o quê** — o código já diz o que faz.
- Comentário desatualizado é pior que nenhum: se mudar o código, atualize o comentário.
- Nada de código comentado — o git guarda o histórico.

## Testes

- Todo bug corrigido ganha um teste que falha antes da correção.
- Um teste = um comportamento. Nome do teste descreve o cenário e o esperado.
- Teste comportamento público, não detalhe interno de implementação.
- Rode os testes antes de commitar.

## Estrutura

- Sem números mágicos: extraia para constante nomeada.
- Duplicou três vezes? Aí sim extraia — duas ocorrências podem ser coincidência.
- Nada de segredo (senha, token, chave) no código. Use variável de ambiente.
- Arquivo `.env` sempre no `.gitignore`.

## Commits

- Um commit = uma mudança lógica coerente.
- Mensagem no imperativo: "adiciona validação de email", não "adicionado" nem "adicionando".
- Primeira linha até ~72 caracteres. Detalhes no corpo, se precisar.
- Não commite código quebrado na branch principal.

## Antes de dar por pronto

1. O código roda?
2. Os testes passam?
3. Removi `console.log`/`print` de debug?
4. Um colega entenderia isso sem eu explicar?
