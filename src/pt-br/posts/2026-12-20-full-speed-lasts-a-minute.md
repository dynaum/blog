---
title: "Velocidade Cheia Dura 1,2 Minuto"
subtitle: "Passei um dia medindo o que modelos open source fazem em um MacBook Air sem ventoinha. As velocidades foram melhores do que eu esperava. Os três limites embaixo delas são a parte que importa antes de você planejar trabalho em cima dessa máquina."
date: 2026-12-20
description: "Inferência local medida em um MacBook Air com M5 base e 32 GB: um modelo de raciocínio de 35B a 49 tokens por segundo, quatro runtimes comparados, e imagens 1024x1024 em 22 segundos. Três limites duros decidem o que você tem permissão de rodar: parâmetros ativos, 72 segundos de velocidade cheia, e memória."
cover: /assets/img/2026-12-20-full-speed-lasts-a-minute.png
coverAlt: "Um laptop prateado fino e fechado sobre uma mesa escura, uma barra forte de luz âmbar escapando da fresta da tampa e refletindo na superfície abaixo, o ambiente em volta quase preto."
---

Fui atrás do DeepSeek V4 Flash no meu laptop. 284 bilhões de parâmetros, 13 bilhões ativos, e o menor build que alguém publica tem 57 GB. O laptop tem 32.

Nenhuma quantização fecha um buraco de 25 GB. Então a pergunta mudou. Não se o grande roda, mas até onde uma máquina sem ventoinha vai antes de parar.

Passei um dia descobrindo.

## A máquina

MacBook Air. M5 base, dez núcleos, 32 GB de memória unificada, sem ventoinha, macOS 26.6.

O número da memória importa mais do que o chip. O macOS e meus apps de sempre ficam parados em 9,5 GB, e o Docker Desktop reserva 8 GB no instante em que sobe, antes de qualquer container rodar. Feche o Docker ou perca um terço da máquina.

## O que roda

Qwen3.6-35B-A3B em 4-bit, 20,4 GB, escreve a 49 tokens por segundo. Em um conjunto de 18 perguntas de raciocínio acertou 16 em 41 minutos. Gemma 4 26B-A4B, 15,4 GB, escreve a 42 tok/s e acertou 17 em 58 minutos.

Os três erros entre os dois modelos foram a mesma falha. Cada um bateu em um teto de 12.000 tokens de pensamento no meio do caminho, não em uma resposta errada. Os dois modelos resolvem o conjunto. O Qwen chega ao fim com menos tokens de pensamento, então as respostas aparecem mais cedo.

Um modelo de raciocínio funcionando em um laptop sem ventoinha. Agora os limites.

## Limite um: parâmetros ativos, não o total

Testei o Qwen3.6-27B denso. Escreveu a 3 a 12 tokens por segundo.

Mesma máquina, modelo menor no papel, dez vezes mais lento que o de 35B. A velocidade de saída aqui é definida pela banda de memória, por volta de 150 GB/s, e um modelo denso lê cada parâmetro para cada token. Um modelo mixture-of-experts com 3 a 4 bilhões ativos lê uma fatia de si mesmo, então roda 4x a 5x mais rápido sendo maior.

Dois números, dois orçamentos. O tamanho total diz se o modelo cabe na memória. O tamanho ativo diz com que velocidade ele escreve. A maioria das páginas de modelo não destaca nenhum dos dois.

## O runtime decidiu mais do que eu esperava

Mesmo modelo, quatro runtimes, mesmos prompts.

| Runtime | Prompt tok/s | Saída tok/s | Primeiro token, prompt de 22K |
| --- | --- | --- | --- |
| mlx-lm 0.32 (MLX 4-bit) | 941 | 42 | 32 s |
| llama.cpp 1.2 (GGUF) | 646 | 30 | 49 s |
| Ollama 0.40 (GGUF) | 590 | 35 | 47 s |
| Ollama 0.40 (motor MLX) | 356 | 40 | 82 s |

A velocidade de saída fica dentro de poucos tokens por segundo nos quatro, que é o teto de banda aparecendo pela segunda vez. A leitura do prompt não. O mlx-lm lê 1,5x a 2,8x mais rápido, e em um prompt de 22.000 tokens a diferença é 32 segundos contra 82 até a primeira palavra aparecer. Aponte um agente de código para um modelo local e essa diferença é quase toda a experiência.

O mlx-lm não ganha em tudo. No Qwen com prompts curtos, o Ollama escreveu 12 por cento mais rápido, 55 tok/s contra 49. O build dele tem 23 GB em vez de 20,4, o que empurrou este Mac para swap, e swap custa mais do que os 12 por cento valem.

## Limite dois: 1,2 minuto

O Air segura a velocidade cheia por cerca de 72 segundos. Depois assenta perto de 60 por cento e fica ali.

O Qwen cai de 53 para 32 tok/s. O Gemma de 46 para 26. Os dois ficam estáveis do minuto três ao minuto dez, então é um degrau único para uma segunda marcha, não uma queda lenta.

Toda velocidade citada para uma máquina sem ventoinha é a velocidade do primeiro minuto. Uma resposta de chat pega ela. Uma rodada de raciocínio de 40 minutos pega o outro número, e o outro número é o que serve para planejar.

## Imagens

mflux, 1024x1024, cinco prompts em quatro modelos.

![Uma grade de vinte imagens geradas, quatro modelos na vertical e cinco prompts na horizontal: um retrato, uma caneca, uma placa de loja, uma paisagem de floresta, e uma ilustração chapada de uma raposa lendo um livro.](/assets/img/2026-12-20-full-speed-lasts-a-minute-grid.jpg)

*De cima para baixo: Z-Image-Turbo, FLUX.2 klein 4B, FLUX.3 klein, Qwen-Image-2.1-Turbo. Todas geradas no Air.*

O FLUX.2 klein 4B devolve uma imagem em 22 segundos sob Apache 2.0. O Z-Image-Turbo leva de 95 a 108 segundos e dá o melhor fotorrealismo. O FLUX.3 klein leva até 183 segundos e vem com licença restrita. O Qwen-Image-2.1-Turbo roda de 74 a 149 segundos, permite só uso de pesquisa, empurrou 5 GB para swap, e foi deletado.

Os quatro escreveram o texto da placa da loja corretamente, coisa que modelos locais não faziam de forma confiável dois anos atrás. Olhe os adesivos da vitrine atrás do primeiro e a falha antiga continua lá.

![Uma placa de madeira comprida e gasta montada acima da porta aberta de uma padaria, FRESH BREAD DAILY em letras escuras entalhadas, pães visíveis pela vitrine à esquerda.](/assets/img/2026-12-20-full-speed-lasts-a-minute-sign-flux2.jpg)

*FLUX.2 klein 4B, 22 segundos.*

![Uma placa de madeira pendurada por duas correntes diante de uma fachada branca de tábuas, FRESH BREAD DAILY em letras brancas grossas com sombra escura.](/assets/img/2026-12-20-full-speed-lasts-a-minute-sign-zimage.jpg)

*Z-Image-Turbo, 95 segundos.*

Quatro vezes mais espera compra uma placa mais limpa e uma fotografia melhor. Para uma miniatura, um rascunho, ou qualquer coisa que vai ser olhada uma vez, 22 segundos e Apache 2.0 ganham.

## Limite três: um trabalho por vez

Gemma e FLUX.2 klein rodam juntos. Pico de 30,3 GB, sem swap novo, a imagem levando 35 segundos em vez de 22 e o modelo caindo para 12 tok/s enquanto a renderização acontece.

Qwen 35B mais qualquer modelo de imagem não cabe. Não é mais lento. Não cabe.

Disco é a versão silenciosa do mesmo problema. Os dois modelos de raciocínio e os três de imagem que eu mantive ocupam uns 65 GB e deixam 24 GB livres, então testar um modelo novo agora significa deletar um antigo primeiro.

Acima de certo tamanho o laptop deixa de ser uma pilha e vira uma fila. Você roda o modelo de raciocínio, ou roda o modelo de imagem, e [saber qual processo é dono dos gigabytes](/pt-br/posts/2026-09-27-agdog-launch/) passa de curiosidade a como você planeja uma tarde.

## No que isso dá

Três bordas. Parâmetros ativos definem a velocidade. Setenta e dois segundos define o número honesto. Memória decide quantas coisas você tem permissão de rodar ao mesmo tempo.

Nenhuma delas te surpreende duas vezes, e essa previsibilidade é o que torna a máquina usável para trabalho real em vez de demonstração.

O modelo de fronteira hospedado ainda ganha quando eu preciso dos dez por cento difíceis, de um contexto longo, ou de uma resposta em menos de dois segundos. O resto, o resumir e etiquetar e rotear que eu defendi que pertence a [modelos menores e mais baratos](/pt-br/posts/2026-06-16-frontier-model-overqualified/), agora roda em hardware que eu já paguei, a uma velocidade que eu consigo prever e a custo nenhum.
