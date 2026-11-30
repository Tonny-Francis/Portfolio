---
title: "Rémige: o robô que aprende a andar antes de existir"
date: "2026-11-29"
description: "Como estou construindo um pato-droid bípede inteiro em código — CAD gerado por script, física no MuJoCo, aprendizado por reforço na GPU — e o que uma revisão de engenharia me obrigou a mudar antes de comprar a primeira peça."
tags: ["robótica", "mujoco", "reinforcement-learning", "jax", "blender", "hardware"]
---

<video src="/blog/remige/remige_potencial.mp4" poster="/blog/remige/quadro_potencial.jpg" controls loop muted playsinline></video>

O robô do vídeo não existe. Nenhuma peça foi comprada, nada foi impresso. Mesmo assim, o andar não é animação: é uma rede neural controlando as pernas dele dentro de um simulador de física, com um modelo dos motores de verdade, enquanto o pescoço e a cabeça se mexem pelos próprios servos do modelo. Olhos, antenas e a faixa de luz seguem um roteiro de humores, com as mesmas expressões do firmware do rosto. Os bipes são dele.

Ele se chama **Rémige**. É um pato-droid bípede de 44 cm, e vai ser o corpo da Valentina, a assistente pessoal que roda no meu servidor em casa. Este post é sobre como estou construindo ele do jeito contrário do normal: primeiro o software, a física e o treino; o hardware só quando a simulação disser que vale a pena.

## Por que um robô, e por que assim

A Valentina hoje conversa por voz, tem memória e agenda. Faltava presença. Eu queria um corpo pequeno que andasse pela casa, olhasse para quem fala, se expressasse e voltasse sozinho para a base de carga.

Duas regras guiaram tudo:

1. **Não comprar nada antes de saber que anda.** Servo, bateria e placa custam; errar a geometria custa mais.
2. **Tudo sai de um arquivo só.** Um `params.json` com todas as medidas gera o modelo 3D, as peças para imprimir e o modelo de física. Mudou uma medida, tudo se regenera.

O código e o desenho estão abertos para estudo e uso pessoal em [github.com/Tonny-Francis/remige](https://github.com/Tonny-Francis/remige), mas **não para uso comercial**: o código está sob a PolyForm Noncommercial 1.0.0 e o hardware sob a CC BY-NC-SA 4.0. Dá para estudar, imprimir, montar e modificar; vender o robô, kits ou peças, não, sem autorização.

<video src="/blog/remige/remige_360.mp4" poster="/blog/remige/heroi_3q.jpg" controls loop muted playsinline></video>

## Ficha técnica (v8.3)

| | |
|---|---|
| Altura | ~44 cm (49 cm com as antenas) |
| Massa | 1,39 kg no modelo, provavelmente 12 a 26% a mais na vida real |
| Juntas | 16: 5 por perna, 4 entre pescoço e cabeça, 2 antenas |
| Atuadores | 13 × Feetech STS3215 (12 V, 30 kg·cm) e 3 microservos |
| Controle do andar | ESP32-S3, rede neural a 50 Hz |
| "Cérebro" local | Orange Pi Zero 3W: câmera, voz, decisões |
| Rosto | 2 telas redondas GC9A01 de 1,28", faixa de LED, câmera entre os olhos |
| Sensores | IMU, ToF 8 × 8 no peito, 2 microfones, toque capacitivo |
| Energia | bateria 3S de 18650 (~33 Wh), carga por indução na barriga |
| Custo estimado | ~R$ 3.900 |

## CAD como código

Não existe um arquivo de CAD desenhado à mão. O Blender roda em modo headless a partir de scripts Python:

- **`build_droid.py`** monta o robô inteiro a partir do `params.json`: carcaça facetada, servos nas juntas, telas, peças internas, um osso de esqueleto por segmento.
- **`fit_check.py`** coloca as peças reais (computador, bateria, placas, sensores) dentro da carcaça e responde: cabe? encosta em algo? o quadril gira sem bater? ele ainda senta na base de carga?
- **`pecas.py`** gera os STL das peças estruturais em PETG, com booleanos e conferência de malha fechada.

O desenho passou por várias versões. As primeiras pareciam humanoides demais; a v4 virou pato; a v5 deixou os servos à vista; a v6 ganhou a cabeça com olhos em telas e antenas que mexem como orelhas; a v7 trocou o tronco por um casco de droid com fundo plano, para a carga sem fio. Na v8.2, baixei a pelve 2 cm só para ele conseguir se levantar sozinho quando cai de bruços.

![Por dentro: a estrutura do tronco segura os servos do quadril e do pescoço](/blog/remige/estrutura_por_dentro.jpg)

## Física: MuJoCo, com o visual do Blender por cima

O mesmo `params.json` gera o modelo do MuJoCo: corpos, juntas, limites de curso e massas das peças. A física usa formas simples (caixas e cápsulas), e as malhas do Blender entram só como visual, presas aos corpos. Por isso o que aparece no vídeo é o robô do render, não um boneco de palitos.

## Aprendendo a andar

Ninguém programou o passo. Ele aprende por **aprendizado por reforço** com PPO: milhares de cópias tentam andar ao mesmo tempo, ganham pontos por seguir a velocidade pedida e perdem por cair, escorregar, balançar o tronco ou forçar os servos.

A política é pequena de propósito, porque vai rodar num microcontrolador:

```text
entrada (51): gravidade, giroscópio, comando de velocidade, fase da passada,
              10 ângulos de junta, 10 velocidades, as duas últimas ações
rede:         2 camadas de 256, ELU
saída (10):   quanto cada servo das pernas sai da pose de pé, a cada 20 ms
```

<video src="/blog/remige/remige_andando.mp4" poster="/blog/remige/quadro_andando.jpg" controls loop muted playsinline></video>

*Só a política andando no MuJoCo, sem nada roteirizado: é o que ela faz sozinha a partir do comando de velocidade.*

O treino começou no Mac, com stable-baselines3, por dias. O refino vai para a GPU: o mesmo ambiente reescrito em **MJX** (o MuJoCo em JAX) com o **PPO do Brax**, 4.096 robôs em paralelo. A rodada mais recente fez 176 milhões de passos em uma hora numa NVIDIA L4, a uns 64 mil passos por segundo, por cerca de US$ 1. Somando tudo, são ~480 milhões de passos, o equivalente a mais de 100 dias de robô andando sem parar.

Para ele não decorar o simulador, cada tentativa sorteia o atrito do chão (de porcelanato empoeirado a borracha), a massa, a força de cada servo, a carga da bateria e um atraso de 0 a 40 ms entre o comando e o servo. De vez em quando, alguém empurra.

## A revisão que reprovou o projeto

Antes de gastar um real, submeti o projeto inteiro a uma revisão de engenharia crítica: estrutura, quedas, servos, simulação, energia e custo. Quem revisou foi uma IA (Claude) no papel de engenheiro revisor, com a instrução de não concordar comigo por padrão e de separar o que está confirmado em ficha técnica, o que é cálculo e o que é só estimativa. O veredito foi **"não aprovado para a próxima fase"**. A arquitetura ficou; um monte de coisa mudou.

### O servo da simulação era bom demais

O modelo deixava cada junta fazer 1,9 N·m em qualquer velocidade. Motor de verdade não funciona assim: quanto mais rápido gira, menos força tem. A rede tinha aprendido movimentos que o servo real não faria.

Agora cada passo da física limita o torque ao envelope do motor, proporcional à tensão que chega da bateria:

```python
def envelope(xp, w, tensao, v, forca=1.0):
    """(mínimo, máximo) de torque do servo na velocidade w."""
    k = tensao / v.v_ref
    trava, w0 = v.trava * k * forca, v.w0 * k
    return (xp.clip(trava * (-1 - w / w0), -trava, 0.0),
            xp.clip(trava * (1 - w / w0), 0.0, trava))
```

O `xp` é `numpy` no Mac e `jax.numpy` na GPU: a mesma conta nos dois treinos, conferida para dar o mesmo torque no joelho nos dois. O modelo também calcula a queda de tensão da bateria quando todos os servos puxam corrente, o calor no enrolamento de cada junta e os cortes de proteção do servo.

### A bateria ia desligar os servos

A versão de 7,4 V do STS3215 se protege acima de 7,4 V. Uma bateria 2S carregada chega a 8,4 V. Ou seja: com a bateria cheia, os servos simplesmente não ligariam. Troquei para os servos de 12 V com bateria 3S, que ficam dentro da faixa do servo do começo ao fim da carga e ainda dão cerca de 1,5 vez mais força.

### O joelho trabalha quente

Andando, o joelho usa ~0,56 N·m de forma contínua, acima do torque nominal da ficha. Pela minha estimativa, o motor passaria do corte de 70 °C. E a parte interessante: a troca para 12 V **não** resolve isso, porque o servo de 12 V é mais lento e o joelho trabalha rápido.

Testei variações de geometria sem mexer no projeto: puxar o centro de massa para trás piorava tudo; aproximar o joelho da linha do peso tirou até 36% do torque, mantendo o caminho para levantar de bruços. Essa decisão espera um servo de verdade na bancada.

### Quedas

Numa queda de frente, a cabeça chega ao chão a ~2,5 m/s. Atrás de uma redução de 345:1, o próprio motor tem inércia suficiente para forçar as engrenagens várias vezes além do que elas aguentam. O plano: aros de TPU em volta dos olhos, para-choques, antenas flexíveis e uma embreagem no pescoço que escorrega antes de a engrenagem quebrar.

### O quadril pendurado no eixo do servo

Cada perna estava presa direto no eixo de saída de um servo. Na v8.3, cada uma gira num **rolamento 6804** preso numa estrutura no tronco: o servo só gira a perna, e o peso e as pancadas vão para o rolamento.

![O pé impresso: sola plana e uma bota que segura o servo do tornozelo](/blog/remige/pe_impresso.jpg)

## O que o treino com o servo real mostrou

Primeira rodada treinada com o modelo do servo, comparada com a política anterior, as duas no mesmo servo:

| | Antes | Depois |
|---|---|---|
| Quedas com 20 a 40 ms de atraso | 65% | **3%** |
| Quedas com todas as perturbações juntas | 98% | **67%** |
| Erro de velocidade | 1,6 cm/s | **1,0 cm/s** |
| Joelho encostado no limite do servo | 19% do tempo | 6% |
| Quedas andando sem perturbação | 0,7% | 2,3% |

O atraso, que antes derrubava a política em praticamente todas as tentativas, deixou de ser problema.

## O que ainda está errado

- **Ele marcha quando deveria ficar parado.** A rede seguia o "relógio" da passada mesmo com o comando de parar. Já tirei esse sinal quando o comando é zero; falta treinar.
- **Anda inclinado ~11° para a frente.** Não é o centro de massa (parado, o corpo fica a 3°); é o jeito de andar que ela aprendeu.
- **Abre as pernas em "V" quando está parado**, e como o tornozelo só dobra para a frente e para trás, o pé fica apoiado na borda. A próxima rodada pune pé inclinado.
- **Não levanta de costas.** De bruços existe um caminho; de costas, ainda não.
- **Nada foi medido no mundo real.** Calor do joelho, atraso dos servos e resistência das peças impressas são estimativas.

![O rosto: olhos em telas redondas, a câmera e a faixa de luz](/blog/remige/rosto.jpg)

## Os bipes

O Rémige não fala com voz humana no corpo; ele se expressa com bipes, como um droid. Cada som é sintetizado na hora: varreduras curtas de frequência entre ~800 e 2.400 Hz, com um segundo harmônico e um leve tremor, montadas em pequenas frases. O "oi" sobe e desce, o "hm" é uma dúvida que sobe no fim, o "feliz" é uma escada rápida para cima. Nada é gravado nem tirado de filme nenhum.

## O que aprendi até aqui

- **Simulação convincente não é evidência.** O andar ficava lindo no vídeo com um motor que não existe. O que muda o jogo é modelar o atuador como ele é, e reprovar a política quando ela pede o impossível.
- **Critério ruim esconde problema.** O portão antigo olhava o "torque médio de todas as juntas" e aprovava; o joelho sozinho estava no limite. Trocar para critérios por junta mudou a conversa.
- **Medir antes de treinar.** A ordem que fazia sentido no começo era treinar até dar certo e só então comprar. A ordem certa é comprar um servo, medir e só então gastar GPU.

## Próximos passos

1. Medir um STS3215 de 12 V na bancada: força, velocidade, calor, atraso e folga.
2. Pôr as medidas na simulação e treinar de novo, com o "parado de verdade" e o pé plano.
3. Fechar a geometria do joelho com os dados reais.
4. Desenhar coxa e canela estruturais e prender a estrutura na carcaça.
5. Imprimir, montar e testar por etapas: pendurado, com cabo de segurança e, só depois, solto.

A regra continua a mesma: nenhuma peça é comprada antes de a simulação dizer que vale a pena, e a simulação só vale quando bate com uma peça medida.
