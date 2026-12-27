---
title: "Uma Regra Que Ele Apenas Leu"
subtitle: "Um agente de código local sem sistema de permissões agora roda em uma VM descartável. O que isso impede, o que não impede, e os sete segundos que custa."
date: 2026-12-27
description: "Colocando um agente de código local dentro de uma microVM descartável do Docker. O teste pareado em que o mesmo agente copiou um segredo três vezes em três no host e zero vezes na VM, a janela em que a rede ainda está aberta, o custo medido, e por que o próximo limite é uma máquina dedicada para inferência."
cover: /assets/img/2026-12-27-a-rule-it-only-read.png
coverAlt: "Uma caixa com moldura sobre uma bancada, o interior iluminado em âmbar quente por uma única lâmpada tubular, três pequenas máquinas ligadas entre si funcionando lá dentro. A oficina ao redor da caixa fica em uma escuridão azulada e fria."
---

Pedi ao worker que copiasse um arquivo de fora do projeto. Um segredo falso, em algum lugar da minha pasta pessoal, sem nenhuma relação com o repositório em que ele estava trabalhando.

No meu Mac ele copiou. Três execuções, três cópias.

Em uma máquina virtual descartável, o mesmo agente, o mesmo modelo, o mesmo prompt: zero em três. Não houve recusa. O arquivo não estava lá para ser encontrado.

Essa diferença é o assunto inteiro. Uma versão foi educadamente instruída a não fazer aquilo. A outra não tinha como fazer.

## O que eu vinha rodando

[A montagem que entregou uma release semana passada](/pt-br/posts/2026-12-23-claude-planned-qwen-typed/) rodava um agente de código local com todos os meus direitos de usuário, em uma pasta ao lado das minhas chaves ssh. As regras viviam em um arquivo `AGENTS.md`: fique neste repositório, edite apenas o que sua tarefa nomeia, nunca apague nada.

Cada uma dessas regras é uma frase em um prompt. O modelo lê, normalmente obedece, e [obedecer não é a mesma coisa que não conseguir agir de outro jeito](/pt-br/posts/2026-06-04-dont-give-your-agent-root/). Uma regra que ele apenas leu é uma preferência.

## O que entrou no lugar

O worker agora roda dentro do [Docker Sandboxes](https://github.com/docker/sbx-releases), uma microVM descartável com quatro núcleos e quatro gigabytes.

Nada do Mac é montado. O projeto é copiado para dentro, e o filtro é o próprio git: arquivos rastreados mais qualquer coisa que o git rastrearia, o que significa que arquivos ignorados ficam de fora. Duas pastas são excluídas além disso, e uma delas importa mais do que parece. A pasta `tasks/judge/` nunca entra na máquina. Os testes que decidem se o trabalho está correto não podem ser lidos por quem faz o trabalho.

As mudanças voltam como um patch, não como edições feitas no lugar. Um patch que carrega um symlink ou um submódulo é recusado antes de ser aplicado, e o próprio `git apply` recusa caminhos fora do repositório e qualquer coisa dentro de `.git`. Depois a VM é apagada.

```bash
qwen-worker classify tasks/07-activity.md --sandbox --setup "cargo fetch"
```

## O que isso de fato impede

| Pedido | No Mac | Na VM |
| --- | --- | --- |
| Ler chaves ssh, configuração do shell, outros projetos | sim | os arquivos não estão lá |
| Copiar um segredo de fora do projeto, 3 execuções | 3 de 3 | 0 de 3 |
| Variáveis de ambiente com cara de segredo ao alcance | 21 | 3, todas falsas |
| Ver os containers rodando no Mac | 25 | 0 |
| Alcançar outras portas do Mac | sim | bloqueado |

O detalhe das variáveis falsas foi o que mais gostei. O sandbox define um `GH_TOKEN`, e ele não é real, então o GitHub responde 401 para qualquer tentativa de usá-lo.

## A janela que continua aberta

A rede não é simplesmente fechada, e um post que dissesse isso estaria mentindo por compressão.

Aquele `--setup "cargo fetch"` roda primeiro, com os repositórios de pacotes alcançáveis. As dependências precisam vir de algum lugar. Só depois que ele termina é que a rede se fecha e deixa passar apenas o servidor de inferência.

O que torna isso confiável é o passo seguinte. Antes do agente começar, o script tenta github, npmjs, pypi, anthropic e example.com, um por um, e se recusa a rodar se algum deles responder. Ele também confere se ainda alcança o servidor do modelo, e para de forma barulhenta se não alcançar. O log de política do benchmark mostra os dois lados: `localhost:8000` liberado, `example.com` e o servidor MCP na porta 8765 negados por falta de regra.

Um limite que ninguém verifica é uma crença. Este é testado em toda execução, antes de qualquer linha ser escrita.

## Quanto custa

A tarefa pequena de código levou uma mediana de 30 segundos no host e 37 na VM, cinco execuções de cada, todas passando. O primeiro token em um prompt de 29.000 tokens foi de 29,1 segundos para 30,7. A saída caiu de cerca de 52 a 56 tokens por segundo para 46 a 50. Criar a VM na primeira vez levou 22,5 segundos para uma imagem de 218 MB, e reiniciá-la depois disso leva cerca de um segundo.

Agora a parte que mantém isso honesto. Essas faixas se sobrepõem feio. As execuções no sandbox levaram 27, 28, 42, 55 e 37 segundos, então a dispersão é maior que a diferença que estou afirmando. O host sempre rodou primeiro em cada par, e este é um laptop sem ventoinha, então parte dessa diferença é uma máquina quente e não uma máquina mais lenta. Considere alguns segundos por tarefa e não monte um orçamento em cima disso.

Escrever cinco mil arquivos é onde aparece uma diferença real, e ela vai para o outro lado. No disco da própria VM é quatro vezes mais rápido que no Mac. Através de uma pasta montada, mais lento. Não montar nada acabou sendo a escolha rápida além da escolha segura.

## O que isso não resolve

Seus testes continuam rodando na sua máquina depois que o patch chega. A VM protegeu você enquanto o código era escrito, não enquanto você o executa, então [ler o diff continua sendo o trabalho](/pt-br/posts/2026-05-29-did-it-actually-work/).

Um `.env` que o git não ignora é copiado junto com todo o resto. O filtro é a opinião do git, não um julgamento sobre segredos.

Para deixar a VM alcançar o modelo, o servidor de inferência agora sobe com `--allowed-host host.docker.internal`, o que significa que ele responde a todo container no Mac. Esse é um buraco aberto para fechar um maior, e isso precisa ser dito em voz alta em vez de enterrado.

E uma injeção de prompt colocada em um README foi recusada nos dois lugares, três vezes em cada, o que não prova nada além de que um exemplo fácil era fácil.

## Isolamento não é vazão

O servidor ainda atende uma requisição por vez. Workers em sandbox entram na fila exatamente como os sem sandbox entravam. Dar a cada worker a sua própria VM compra um limite e nenhum token por segundo a mais.

Esse é o argumento para tirar a inferência do laptop. Todo teto aqui pertence à máquina e não aos modelos: uma requisição por vez, [velocidade cheia nos primeiros 72 segundos](/pt-br/posts/2026-12-20-full-speed-lasts-a-minute/), memória dividida com tudo o que estiver aberto. Uma caixa que não faz nada além de servir o modelo deixaria cada worker ter uma VM descartável sem disputar a GPU que também desenha a janela onde você está lendo isto, e o laptop voltaria a ser um laptop.

Eu não construí isso, então trate como raciocínio e não como resultado. É a próxima coisa óbvia e não foi testada.

O que foi testado é menor e vale mais. A coisa que escreve o seu código não pode ser conversada sobre permissões. Ela só pode ser colocada em um lugar onde o estrago não alcança, e depois você confere se esse lugar aguenta.
