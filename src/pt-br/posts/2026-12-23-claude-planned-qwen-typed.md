---
title: "O Claude Planejou. O Qwen Digitou."
subtitle: "Uma release saiu durante a noite em um laptop sem ventoinha. Um modelo aberto de 35B escreveu cada linha de código e de teste. O modelo de fronteira planejou, julgou e nunca tocou em src/."
date: 2026-12-23
description: "Como uma release foi construída com um modelo de fronteira como orquestrador e juiz e um modelo aberto local como trabalhador. O contrato que torna a delegação segura, os testes escondidos que o trabalhador nunca vê, os números reais de 12 tarefas e por que três trabalhadores em paralelo foram mais lentos que um."
cover: /assets/img/2026-12-23-claude-planned-qwen-typed.png
coverAlt: "Uma luminária de oficina pendurada joga uma luz âmbar quente sobre um grande desenho técnico preso a uma parede azul escura. Abaixo dela, uma longa bancada lotada de máquinas e ferramentas antigas fica quase inteiramente na sombra."
---

Sete das minhas sessões do Claude Code estavam paradas, sem fazer nada. O monitor mostrava as sete trabalhando. Noventa e quatro testes passando não tinham opinião sobre isso.

O código estava correto. A premissa por trás dele estava errada. O Claude Code reescreve algumas linhas de metadados no transcript de uma sessão ociosa a cada 30 ou 60 segundos, então a data de modificação do arquivo continua fresca enquanto a entrada real mais recente tem dias. Medir atividade pela data do arquivo faz toda sessão estacionada parecer ocupada para sempre.

Nenhum teste daquela suíte poderia ter pego isso. Os fixtures foram construídos a partir da mesma ideia errada. Encontrar o problema exigiu rodar o monitor em uma máquina real e saber de qual número desconfiar.

Cada linha do código onde esse bug morava foi escrita por um modelo aberto de 35B, em um laptop sem ventoinha.

## O que foi entregue

O [agdog](/pt-br/posts/2026-09-27-agdog-launch/) [0.6.0](https://github.com/dynaum/agdog) saiu hoje de manhã. Doze arquivos de tarefa, onze funcionalidades e uma correção de CI. As doze passaram na primeira tentativa. Cerca de 81 minutos de trabalho dos workers, uma hora e quarenta e cinco de relógio, a maior parte durante a noite. Noventa e quatro testes, zero avisos do clippy, dezoito testes escondidos que os trabalhadores nunca viram.

O modelo de fronteira não escreveu nenhum código fonte. Ele rodou `cargo fmt` em dois diffs. Essa foi toda a digitação dele.

## Dois trabalhos, não um

Escrevi em junho que [o modelo de fronteira é qualificado demais](/pt-br/posts/2026-06-16-frontier-model-overqualified/) para a maior parte do que as pessoas mandam para ele. Os exemplos na época eram burocráticos: resumir, classificar, rotear. A linha se moveu. A camada barata agora escreve código que entra em uma release.

A outra metade não se moveu. Decidir o que construir, escolher de qual premissa desconfiar e julgar se o resultado está de fato certo continua sendo do modelo caro, e é essa metade que decide se a coisa toda funciona.

## O contrato é o que torna isso seguro

Entregar código de produção para um modelo local parece imprudente até você ver o quão pouco ele pode decidir.

Antes de qualquer worker começar, nós fixamos as interfaces. O `CONTRACT.md` guarda os nomes, as assinaturas, os tipos e qual papel é dono de qual arquivo. O `AGENTS.md` guarda as regras: fique neste repositório, edite apenas os arquivos que sua tarefa nomeia, nunca toque no contrato nem no juiz, nunca apague nada, nunca rode git commit, rode sua verificação e pare.

Depois, um arquivo de tarefa por unidade de trabalho:

```
## Files to edit
- src/model.rs: add `pub enum Activity` and the `local_model` field on `Agent`.
- src/classify.rs: add `classify_with`; make `classify` call it with Activity::Unknown.

## Notes
- SplashStats derives Debug, Clone, PartialEq, Default but not Serialize.
  That is why the field is #[serde(skip)].

## Check (run at the end)
`cargo fmt && cargo test`
Every line must say ok.
```

Esse é o trabalho inteiro. Sem escolhas de design, sem explorar o código, sem decidir o que é bom. O worker digita o que o contrato já resolveu, roda um comando e para. As peculiaridades que ele levaria uma hora para descobrir são entregues na seção de notas, porque o modelo caro já pagou por aquela hora.

## Um worker dizendo "pronto" não vale nada

Dezoito testes de juiz viviam fora dos worktrees dos workers. Eles nunca viram esses testes, então não tinham como escrever código que satisfaz um teste em vez do requisito.

Depois de cada tarefa: rodar a verificação, ler o diff, rodar o juiz, commitar no verde. Uma falha vira um novo arquivo de tarefa que cita a saída exata do erro. Três falhas na mesma tarefa e a execução para e volta para mim.

O portão final foi clippy, fmt, a suíte completa, os testes escondidos e uma execução real nesta máquina. A execução real encontrou as sete sessões ociosas. Ler um diff encontrou um panic que ninguém tinha pedido para procurar: o parser de timestamp fatiava strings por índice de byte, então um único caractere não ASCII derrubaria o monitor. [Conferir a saída é o trabalho](/pt-br/posts/2026-05-29-did-it-actually-work/), e uma suíte verde não é essa conferência.

## Rápido o bastante para valer a pena

O Qwen4-35B-A3B no Splash escreveu a 45 ou 48 tokens por segundo e leu prompts a cerca de 1.300. O primeiro token em um prompt de 22.000 tokens levou 19,7 segundos.

Tokens por segundo acabou sendo o número chato. Este é o que mudou minha opinião:

| Modelo, engine | Seis perguntas difíceis | Tempo total |
| --- | --- | --- |
| Qwen4-35B-A3B, Splash | 6/6 | 2,6 min |
| Qwen3.6-35B-A3B, mlx-lm | 4/6 | 24 min |
| Gemma 4 26B-A4B, mlx-lm | 5/6 | 32 min |

O Qwen4 respondeu as seis em menos de três minutos. Os dois modelos que eu vinha rodando levaram dez vezes mais para fazer pior. A diferença não é throughput, é quantos tokens de raciocínio cada um gasta antes de se comprometer com uma resposta.

Mais um número decide se isso é usável. O agente que usei como worker, o pi, tem um prompt de sistema de cerca de 1,6 mil tokens. O do Claude Code fica entre 19 mil e 33 mil. Em um modelo local, tamanho de prompt é tempo de relógio antes da primeira palavra aparecer.

## O exército não funcionou

Comecei com três workers ao mesmo tempo, cada um no seu worktree do git. Tarefas que levam de um a quatro minutos sozinhas levaram de seis a quinze. O Splash planeja uma única requisição concorrente em contexto de 128K, então três workers em sua maioria ficam na fila atrás uns dos outros em uma GPU só. A skill que escrevi agora diz para rodar um de cada vez. O paralelismo só paga na janela em que um worker está compilando e outro está gerando.

## Rodando isso você mesmo

Quatro partes: um engine, um worker, um repositório que declara suas regras e um loop.

O engine é o [Splash](https://github.com/incoai/splash), Apache-2.0, feito para Apple silicon. Ele transmite os experts de um modelo mixture-of-experts a partir do SSD, que é o motivo de um modelo de 32,8 GB rodar em uma máquina de 32 GB.

```bash
brew install incoai/tap/splash
splash serve --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
  --port 8000 --language-only --max-cache-disk 0 --max-context 128K
```

A primeira carga leva cerca de 30 segundos e ele libera a memória de novo depois de 10 minutos ocioso. Você passa a ter uma API compatível com OpenAI em `127.0.0.1:8000/v1`.

O worker é o [pi](https://github.com/earendil-works/pi), MIT, um agente de código pequeno o bastante para valer apontar para um modelo local.

```bash
npm i -g @earendil-works/pi-coding-agent
```

Adicione o provider em `~/.pi/agent/models.json`:

```json
{ "providers": { "splash": {
  "baseUrl": "http://127.0.0.1:8000/v1",
  "api": "openai-completions",
  "apiKey": "local",
  "models": ["unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M"]
} } }
```

O repositório precisa de três coisas antes da primeira tarefa: tudo commitado, um `AGENTS.md` com as regras acima e um `CONTRACT.md` que o orquestrador escreve e os workers podem ler mas nunca editar. Mantenha seus testes de juiz em uma pasta que os arquivos de tarefa nunca mencionam.

Depois, um comando por tarefa:

```bash
pi --provider splash --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
   --thinking high --no-session --mode json \
   "You are the classify worker. Read tasks/07-activity.md and do exactly that
    task. Follow the rules in AGENTS.md and CONTRACT.md. Run the task's check
    command at the end, then stop and report in 3 lines or fewer." \
   > logs/workers/classify.jsonl
```

O `--mode json` grava cada evento, raciocínio incluído, então uma tarefa que falhou pode ser diagnosticada pelo fim daquele log em vez de adivinhada. Depois você roda a verificação, lê o `git diff`, roda o juiz escondido e commita no verde.

Embrulhe isso em um script uma vez e cada tarefa vira um comando. Escreva também as regras do orquestrador, porque a disciplina que decide o resultado é não escrever o código você mesmo quando um worker está lento e você já consegue ver a correção.

## O que isso não resolve

O pi não tem sistema de permissões. Os workers rodaram com todos os meus direitos. Cada regra no `AGENTS.md` é texto em um prompt, não uma sandbox, e [um prompt não é uma permissão](/pt-br/posts/2026-06-04-dont-give-your-agent-root/). Por isso eu só delego dentro de uma pasta de projeto, no git, com tudo commitado antes da primeira tarefa, o que deixa uma execução ruim a um `git checkout .` de distância. Isso é cinto de segurança, não freio. Depois de publicar este post eu movi os workers para uma VM descartável, e [medi o que isso impede e o que não impede](/pt-br/posts/2026-12-27-a-rule-it-only-read/).

A parte honesta é a divisão em si. O plano, o contrato e os testes de juiz eram o pensamento, e a camada barata não fez nada disso. [O laptop tem limites duros](/pt-br/posts/2026-12-20-full-speed-lasts-a-minute/) e o modelo que roda nele tem limites mais duros ainda.

A pergunta nunca foi o tamanho da tarefa. Doze tarefas foram para um modelo em que eu não confiaria com uma instrução vaga, e as doze acertaram de primeira, porque nenhuma delas era vaga. Escreva o contrato, segure os testes, leia cada diff, e a digitação vira trabalho da camada barata.

Pule qualquer uma dessas três, e nenhum modelo é grande o bastante para te salvar.
