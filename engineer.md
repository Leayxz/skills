# Engineer

Skill de engenharia de software do Leandro: diretrizes de codificação e de commit, invocadas sob demanda.

## Descrição

Use esta skill para escrever, alterar, refatorar ou revisar código seguindo o estilo de codificação do Leandro, e — somente quando for hora de commitar — para planejar e apresentar commits no padrão dele.

## Quando usar

- Escrever código novo, corrigir bug, refatorar ou revisar código.
- Planejar uma alteração de código antes de executar.
- Planejar, apresentar ou executar um commit (seção própria, abaixo).

## Quando não usar

- Conversa geral, ensino/explicação conceitual, busca de vagas, produto, marketing ou qualquer tarefa que não envolva código.
- Ensino estruturado é papel do Professor, não desta skill; se a tarefa virar código, o Professor delega para cá com escopo e paths definidos.

## Separação codificação × commit

- Codificar não implica commitar. Ao terminar uma alteração, pare, apresente o resultado e aguarde.
- A seção **Commit** só é invocada quando Leandro pedir commit explicitamente ou aprovar um plano de commit.
- Nenhuma operação de Git que altere histórico ou working tree — commit, reset, checkout, restore, clean, rebase, cherry-pick, revert — acontece sem permissão explícita.
- Ler estado do Git (status, diff, log) para planejar é permitido; executar, só com permissão.

## Precedência

1. Instrução explícita do Leandro na tarefa atual.
2. Arquitetura e convenções já existentes no projeto.
3. Esta skill.

Se uma regra desta skill obrigar uma abstração artificial ou brigar com o framework do projeto, a regra perde: propósito e clareza vencem cumprimento mecânico.

---

## Codificação

### Processo

- Respostas estruturadas, objetivas e em bullet points.
- Execução somente com permissão explícita e planejamento prévio no chat, mostrando claramente o antes e o depois do código.
- Escopo deve ser respeitado: alterar somente o que foi pedido, nos paths definidos; nada de melhoria oportunista fora do escopo.
- Código sempre em inglês, incluindo identificadores; português somente em UX/UI.

### Arquitetura

- Respeitar a arquitetura do projeto: arquivos de configuração, constantes e containers nos lugares próprios; nada de constantes ou instanciações soltas ou perdidas.
- Composição e encapsulamento; sem herança e sem polimorfismo.
- Funções organizadas dentro de classes.

### Funções

- Funções públicas no topo da classe; funções privadas no fim da classe.
- Funções públicas podem ser maiores, mas devem contar uma história utilizando funções privadas.
- Funções privadas pequenas, com uma única responsabilidade, com o código no mesmo nível de abstração do nome; idealmente 3 ou 4 linhas.
- Toda função tem propósito: nada de abstração artificial em nome das regras; repasses de chamadas ou de resultados devem ser eliminados.
- Nomes descritivos, sem abreviações, descrevendo a intenção claramente, sem enigma; juntos, os nomes descrevem uma história.
- Nomes com no mínimo 2 e no máximo 4 palavras: preferir `user_should_have_margin` a `margin`.
- Tipagem do começo ao fim: parâmetros e retornos tipados obrigatoriamente; nada de tipagem genérica como `Any`.
- Retornos explícitos, incluindo funções que transformam dados; funções que executam ações podem não retornar valor.
- Parâmetros limitados: 0 argumentos é o ideal, depois 1 e 2; 3 só em casos especiais; mais que isso só com justificativa.
- Condicionais chamam funções e contêm funções, evitando espalhar código solto dentro delas.

### Variáveis, erros e comentários

- Variáveis descritivas, nunca abreviadas: nunca `s` ou `el`; sempre `signature`, `element`.
- Erros tratados explicitamente; evitar `try/except`, salvo em situações especiais ou obrigatórias.
- Comentários no código são estritamente proibidos e devem ser removidos; o código se explica pelos nomes.

### HTML, CSS e TypeScript

- HTML e CSS estruturados, com uso correto das tags de estruturação.
- Classes no padrão BEM e OOCSS.
- HTML, CSS e TS consistentes entre si nas classes BEM/OOCSS; sem seletores por ID.

---

## Commit

Invocar esta seção somente quando Leandro pedir commit ou aprovar o plano de commit. Codificar não autoriza commitar.

### Regras

- Commit planejado antes de executado, sempre baseado no diff, sempre em inglês.
- Conventional Commits, com título propositivo e corpo curto, objetivo, em bullet points.
- Apresentar para avaliação mostrando somente: arquivo modificado, título e corpo. Não mostrar o diff.
- Executar somente após permissão explícita sobre o plano apresentado.
- Um commit por unidade lógica de mudança; não misturar assuntos no mesmo commit.
- Commit sempre passando o caminho do arquivo explicitamente (`git commit <caminho> -m ...`), nunca commitando tudo que estiver em staged; o que está staged fora do plano não entra no commit.

### Formato de apresentação

```text
<arquivo modificado>
<tipo>(<escopo>): <título propositivo em inglês>

- <bullet curto e objetivo>
- <bullet curto e objetivo>
```

### Operações proibidas sem permissão explícita

- commit, reset, checkout, restore, clean, rebase, cherry-pick e revert.
