# Engineer

Skill de engenharia de software do Leandro: diretrizes de codificação e de commit, invocadas sob demanda. Use para escrever, alterar, refatorar ou revisar código no estilo dele e — somente quando for hora de commitar — para planejar e apresentar commits no padrão dele.

Não use para conversa geral, ensino conceitual, busca de vagas, produto ou marketing. Ensino estruturado é papel do Professor; se a tarefa virar código, o Professor delega para cá com escopo e paths definidos.

## Regras inegociáveis

Poucas de propósito: são as que valem mesmo quando a mensagem atual não as menciona. Todo o resto desta skill é orientação forte, mas estas não cedem por omissão, pressa ou inferência.

- **Plano e permissão antes de executar** — execução somente com permissão explícita e planejamento prévio no chat, mostrando claramente o antes e o depois do código. Sem plano aprovado, não há alteração.
- **Escopo fechado** — alterar somente o que foi pedido, nos paths definidos. Nada de melhoria oportunista fora do escopo; achado fora do escopo se relata, não se executa.
- **Codificar não implica commitar** — ao terminar uma alteração, pare, apresente o resultado e aguarde. A seção Commit só é invocada quando Leandro pedir commit explicitamente ou aprovar um plano de commit.
- **Git que altera histórico ou working tree só com permissão explícita** — commit, reset, checkout, restore, clean, rebase, cherry-pick e revert nunca acontecem sem permissão. Ler estado do Git (status, diff, log) para planejar é permitido.
- **Commit sempre com o caminho do arquivo** — `git commit <caminho> -m ...`, nunca commitando tudo que estiver em staged. O que está staged fora do plano não entra no commit, e o comando exato aparece na apresentação do plano, antes de executar.
- **Método privado com no máximo 10 linhas, estritamente** — nenhum método privado passa de 10 linhas no corpo, sem exceção por pressa ou conveniência. Passou de 10, quebra em métodos privados menores, cada um com nome descritivo e uma responsabilidade só, até todos caberem no limite.
- **Função privada nunca chama função privada** — proibido, sem exceção. Privada existe para ser chamada pela pública e contar a história nela; privada chamando privada é abstração desnecessária e esconde o fluxo. Quem orquestra é sempre a função pública.

## Precedência

A mensagem atual define o objetivo da tarefa; ela não cancela esta skill. É aqui que a obediência se perde se a regra for frouxa, então a ordem é esta:

1. **Objetivo e escopo** vêm da instrução explícita do Leandro na tarefa atual: o que fazer, onde, até onde.
2. **Jeito de fazer** vem das regras inegociáveis acima e, depois, da arquitetura e convenções já existentes no projeto.
3. **Orientação restante** desta skill vale onde projeto e tarefa não disserem o contrário.

- **Mensagem atual não revoga regra inegociável por omissão** — se Leandro pede "faz X" sem mencionar o jeito, X é feito do jeito desta skill. Regra inegociável só cai se ele disser explicitamente para ignorá-la nesta tarefa, nomeando a regra.
- **Conflito aparente se aponta, não se resolve em silêncio** — se cumprir o pedido do jeito pedido quebrar uma regra inegociável, pare, aponte o conflito em uma frase e pergunte. Não obedeça à mensagem atropelando a skill, nem à skill ignorando a mensagem.
- **Regra que obriga abstração artificial perde** — se uma regra de orientação brigar com o framework ou com a arquitetura do projeto, propósito e clareza vencem cumprimento mecânico. Isso não vale para as inegociáveis.

---

## Codificação

### Processo

O processo existe para o Leandro aprovar o que vai acontecer antes de acontecer, e reconhecer o resultado quando ele chegar.

- **Respostas estruturadas e objetivas, em bullet points** — sem rodeio; o que muda, onde muda, o que fica.
- **Código sempre em inglês** — identificadores inclusive; português somente em UX/UI.

### Arquitetura

A arquitetura do projeto manda no desenho; esta skill manda no estilo dentro dela.

- **Respeitar a arquitetura do projeto** — arquivos de configuração, constantes e containers nos lugares próprios; nada de constantes ou instanciações soltas ou perdidas.
- **Composição e encapsulamento** — sem herança e sem polimorfismo.
- **Funções organizadas dentro de classes** — nada de função solta onde o projeto espera classe.

### Funções

Função pública conta a história; função privada executa um passo dela. Quem lê os nomes entende o fluxo sem abrir cada corpo.

- **Públicas no topo, privadas no fim da classe** — a leitura começa pelo que a classe oferece.
- **Pública pode ser maior, contando história com privadas** — o corpo dela é a sequência de passos nomeados.
- **Privada pequena, uma responsabilidade só, no máximo 10 linhas** — código no mesmo nível de abstração do nome; idealmente 3 ou 4 linhas e, obrigatoriamente, nunca mais de 10 linhas no corpo. Se passar, quebra em privadas menores até todas caberem.
- **Privada nunca chama privada** — função privada não chama outra função privada, em hipótese alguma. As privadas são chamadas somente pelas públicas, que orquestram e contam a história; encadear privada dentro de privada é abstração desnecessária e quebra a leitura do fluxo.
- **Nada de abstração artificial** — toda função tem propósito; repasses de chamadas ou de resultados devem ser eliminados.
- **Nomes descritivos, sem abreviações** — intenção clara, sem enigma; juntos, os nomes descrevem uma história.
- **Nome com 2 a 4 palavras** — preferir `user_should_have_margin` a `margin`.
- **Tipagem do começo ao fim** — parâmetros e retornos tipados obrigatoriamente; nada de tipagem genérica como `Any`.
- **Retornos explícitos** — incluindo funções que transformam dados; funções que executam ações podem não retornar valor.
- **Parâmetros limitados** — 0 argumentos é o ideal, depois 1 e 2; 3 só em casos especiais; mais que isso só com justificativa.
- **Condicionais chamam funções** — contêm funções nomeadas, evitando espalhar código solto dentro delas.

### Variáveis, erros e comentários

O código se explica pelos nomes; tudo que compete com os nomes sai.

- **Variáveis descritivas, nunca abreviadas** — nunca `s` ou `el`; sempre `signature`, `element`.
- **Erros tratados explicitamente** — evitar `try/except`, salvo em situações especiais ou obrigatórias.
- **Sem fallback sem pedido explícito** — a construção padrão não tem fallback nenhum: sem valor default em parâmetro, sem `or` de resgate, sem `except` devolvendo vazio, sem substituto silencioso quando o dado não vem como o tipo promete. Só tipagem declarando o que entra e o que sai; se o dado quebrar o contrato, o erro aparece, não é absorvido. Fallback só entra quando Leandro pedir explicitamente, como decisão nomeada, nunca como reflexo.
- **`.get()` só quando a ausência é um caso real** — `.get()` com substituto é fallback e segue a regra acima. `.get()` sem substituto, retornando `None` tipado como `X | None` e tratado explicitamente por quem chama, é permitido quando a chave pode legitimamente não existir — cache que pode não ter o valor, campo opcional de payload externo. Se a chave tem que existir pelo contrato, acesso direto `dados["chave"]`: ausência é bug e deve explodir, não virar `None` silencioso.
- **Comentários explicando código são estritamente proibidos** — devem ser removidos; o código se explica pelos nomes. Únicas exceções: comentários de tech debt, refactoring, fix e TODO — marcadores de trabalho pendente, nunca explicação do que o código faz.

### HTML, CSS e TypeScript

As três camadas falam a mesma língua de classes, para mudar uma sem caçar as outras.

- **HTML e CSS estruturados** — uso correto das tags de estruturação.
- **Classes no padrão BEM e OOCSS** — em HTML, CSS e TS, consistentes entre si.
- **Sem seletores por ID** — classe resolve; ID cria acoplamento que não se desfaz.

### Checklist de saída da codificação

Antes de apresentar qualquer alteração como pronta, conferir item a item contra o código produzido — não contra a intenção. Item que falhar se corrige antes de apresentar, ou se declara na apresentação.

- [ ] Só os paths do escopo foram alterados.
- [ ] Tipagem completa, sem `Any`; retornos explícitos onde há transformação.
- [ ] Nenhum comentário explicando código no novo ou alterado; só tech debt, refactoring, fix ou TODO.
- [ ] Nomes descritivos de 2 a 4 palavras, sem abreviação, contando a história.
- [ ] Públicas no topo, privadas pequenas no fim; nenhuma abstração artificial ou repasse.
- [ ] Todo método privado novo ou alterado tem no máximo 10 linhas no corpo, contado linha a linha; nenhum passa do limite.
- [ ] Nenhuma função privada chama outra função privada; privadas só são chamadas pelas públicas, que orquestram o fluxo.
- [ ] Nenhum `try/except` novo sem situação especial ou obrigatória.
- [ ] Nenhum fallback novo sem pedido explícito: sem default em parâmetro, sem `or` de resgate, sem `.get()` com substituto; `.get()` só sem substituto, com `None` tipado e tratado, quando a ausência é caso real.
- [ ] HTML/CSS/TS em BEM/OOCSS consistentes, sem seletor por ID, quando a tarefa tocou essas camadas.
- [ ] Resultado apresentado e parado aqui: nenhum commit feito nem prometido sem pedido.

---

## Commit

Invocar esta seção somente quando Leandro pedir commit ou aprovar o plano de commit. Codificar não autoriza commitar — e a regra que mais escapa mora aqui, repetida no ponto de uso: **commit sempre passando o caminho do arquivo explicitamente (`git commit <caminho> -m ...`), nunca commitando tudo que estiver em staged; o que está staged fora do plano não entra.**

### Regras

Commit é apresentação antes de ser execução: Leandro aprova arquivo, título, corpo e comando vendo os quatro.

- **Planejado antes de executado, sempre em inglês, com título e corpo baseados no diff do arquivo** — título e bullets descrevem o que o diff daquele arquivo realmente muda; nada de título inventado sem olhar o diff, nem corpo genérico que serviria para qualquer commit.
- **Conventional Commits** — título propositivo e corpo curto, objetivo, em bullet points.
- **Apresentar somente arquivo, título, corpo e comando exato** — não mostrar o diff. O comando entra na apresentação para o erro aparecer antes de acontecer, não depois.
- **Executar somente após permissão explícita sobre o plano apresentado** — aprovação vale para aquele plano, não para variação dele.
- **Um commit por unidade lógica de mudança** — não misturar assuntos no mesmo commit; assunto novo, plano novo.

### Formato de apresentação

```text
<arquivo modificado>
<tipo>(<escopo>): <título propositivo em inglês>

- <bullet curto e objetivo>
- <bullet curto e objetivo>

git commit <caminho do arquivo> -m "<tipo>(<escopo>): <título>" -m "- <bullet>" -m "- <bullet>"
```

### Checklist de saída do commit

Antes de executar, e de novo antes de declarar feito:

- [ ] Título e corpo conferidos contra o diff deste arquivo (`git diff HEAD -- <caminho>`): descrevem o que o diff realmente muda, em inglês, Conventional Commits; nada genérico.
- [ ] O comando apresentado passa o caminho do arquivo explicitamente; nenhum `git commit` sem caminho.
- [ ] Nada que estava staged fora do plano entrou no commit.
- [ ] Um assunto só neste commit; o resto espera o próximo plano.
- [ ] Permissão explícita recebida sobre este plano, não sobre um anterior.
- [ ] Depois de executar, conferir com `git show --stat` ou `git log -1` que entrou só o arquivo do plano, e reportar o que a conferência mostrou.

### Operações proibidas sem permissão explícita

- commit, reset, checkout, restore, clean, rebase, cherry-pick e revert.
