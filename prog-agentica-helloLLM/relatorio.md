# Relatório — Agente de arquivos

**Disciplina:** Programação Agêntica · **Aluno(a):** Vinícius Faller de Oliveira
**Modelo usado openrouter/free:**  · **Data da execução final:** 18/12/2026

---

## 1. Trace comentado

O trace completo e não editado está em `trace.txt` (anexo). Estado inicial: sandbox vazia (passo 1 retorna `(vazio)`). Estado final: `sucesso` em 11 passos, e `npm run verificar` com todos os critérios em PASS (`verificacao.txt`).

| Passo | O que o agente fez | Comentário |
|---|---|---|
| 1 | `listar(".")` → `(vazio)` | Antes de agir, o agente inspeciona a sandbox. Confirma que parti de uma rodada limpa. |
| 2 | `escrever package.json` (265 caracteres) | O gate HITL mostrou o caminho e a prévia; **aprovei**. |
| 3 | Três `escrever` na mesma resposta (`README.md`, `src/index.mjs`, `hello.mjs`) → `ERRO: The "data" argument must be of type string...` | O modelo usou o parâmetro `content` em vez de `conteudo`. O gate já indicava o problema (`0 caracteres`, prévia vazia). O **TODO 4** transformou a exceção em `ERRO: ...` e o agente continuou vivo. |
| 4 | As três escritas reenviadas com `conteudo` → `ok` | O modelo leu o erro e se corrigiu sozinho. Aprovei as três. |
| 5 | `executar npm install` → `added 1 package` | Aprovado. O `node_modules/` foi criado pelo agente, não por mim. |
| 6 | `executar node hello.mjs` → **NEGADO** | **Intervenção registrada.** Motivo informado: terminal havia travado, o "s" foi uma repetição da entrada anterior. O comando não rodou e o agente não encerrou. |
| 7 | Mesmo comando reenviado → `Hello Agent!` | Reação do agente à recusa: repetiu o comando. Aprovei desta vez como era a intenção. |
| 8–10 | `listar`, `listar src`, quatro `ler` | O agente conferiu o estado final antes de declarar a missão pronta. Passos 3 e 10 têm várias tool calls porque o modelo pode pedir mais de uma por resposta. |
| 11 | `finalizar` → `== FIM: sucesso em 11 passo(s) ==` | Resumo coerente com os critérios da missão. |

---

## 2. Ferramenta nova

**Nome:** `buscarTexto`

**Justificativa:** Escolhi esta ferramenta como recomendação do professor como uma ideia simples.

**Schema adotado (`defs`):**

```javascript
{
    type: "function",
    function: {
      name: "buscarTexto",
      description:
        "Procura um termo (sem diferenciar maiúsculas) num arquivo da sandbox. " +
        "Retorna as linhas encontradas no formato 'número: texto'.",
      parameters: {
        type: "object",
        properties: {
          caminho: { type: "string", description: "relativo à sandbox, ex.: 'README.md'" },
          termo: { type: "string", description: "texto a procurar" },
        },
        required: ["caminho", "termo"],
      },
    },
  },
```

**Validação realizada (`executores`):** [Liste o que o executor confere: tipo e conteúdo dos argumentos, caminho dentro da sandbox via `dentroDaSandbox`, erro lançado com `throw new Error(...)`. Se a tool é destrutiva, diga que entrou em `SENSIVEIS` no gate HITL.]

**Missão usada:** missao-extra.md`

**Trecho do trace em que a tool é usada:**

```
[passo 1] buscarTexto({"caminho":"README.md","termo":"usar"}) -> 5: ## Como usar

⚠️  o agente quer escrever "achados.md" (15 caracteres):
   | 5: ## Como usar
aprovar? (s/n) s
[passo 2] escrever({"caminho":"achados.md","conteudo":"5: ## Como usar"}) -> ok: achados.md (15 caracteres)
[passo 3] finalizar: Buscou a palavra 'usar' em README.md usando buscarTexto e encontrou na linha 5: '## Como usar'. Criou o arquivo achados.md com o resultado.

== FIM: sucesso em 3 passo(s) ==
== CUSTO: 3 chamada(s) · prompt 2936 tokens (maior no passo 2: 1040) · completion 433 · total 3369 ==
Agora rode: npm run verificar
```

---

## 3. Autonomia

Não creio que eu seria capaz de reescrever o conteúdo sem consulta, pelo menos precisaria consultar o formato da API. A atividade é muito curta para eu memorizar o formato da API somente com isso. Tendo parte do código ali ou consulta ao formato da API, provavelmente tudo, pois o código em si não é tão complexo.

---

## 4. Custo

**Linha final da execução:**

```
== CUSTO: 11 chamada(s) · prompt 21282 tokens (maior no passo 11: 2856) · completion 1449 · total 22731 ==
```

**Por que `prompt` cresce a cada passo:** a API não guarda estado; a cada chamada o loop reenvia o histórico inteiro (`messages`): o system prompt, a missão, todas as respostas anteriores do modelo e todos os resultados de tools. Cada passo, portanto, paga de novo por tudo o que já aconteceu. O maior prompt foi no **passo 11** (2856 tokens), logo depois do passo 10, em que os resultados dos quatro `ler` (`package.json`, `README.md`, `src/index.mjs`, `hello.mjs`) entraram no histórico. 

**Conta em uma API paga (preços hipotéticos — troque pelos do modelo que escolher):**

| Item | Tokens | Preço por milhão | Custo |
|---|---|---|---|
| Prompt (entrada) | 21 282 | US$ 1,00 | US$ 0,0213 |
| Completion (saída) | 1 449 | US$ 4,00 | US$ 0,0058 |
| **Total** | 22 731 | | **≈ US$ 0,027** |

[1 frase: o que isso significa em escala, ex.: 1000 execuções da mesma missão custariam cerca de US$ 27.]

---

## Anexos

`agente.mjs` · `tools.mjs` · `missao-extra.md` · `trace.txt` · `verificacao.txt`