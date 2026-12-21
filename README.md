# Discoporto

Jogo de terror em primeira pessoa que roda no navegador, passado de noite no Campus Universitário do Araguaia da UFMT, em Pontal do Araguaia / Barra do Garças (MT).

Às 23h47 uma luz desce da Serra Azul, a energia do campus cai e o portão eletrônico trava com você do lado de dentro. Aliens altos e magros começam a andar entre os blocos. Para sair, você precisa achar 8 itens espalhados pelo campus sem ser pego. Os itens mudam a cada partida.

### ▶ [Jogar no navegador](https://gustavo-red.github.io/Discoporto/)

Funciona melhor no computador, com fone de ouvido. O primeiro carregamento baixa uns 17 MB (o modelo do campus).

![Sala de aula no escuro, iluminada só pela lanterna](imagens/sala-de-aula.jpg)

| | |
|---|---|
| ![Porta de uma sala aberta, vista do corredor](imagens/porta-da-sala.jpg) | ![Um alien andando ao lado de um bloco](imagens/alien.jpg) |

---

## ⚠️ Sobre o modelo 3D do campus

**O modelo 3D do campus não foi feito por mim.**

Ele vem do projeto **"UFMT Campus Araguaia Visita 3D"**, de **Jefferson N. Bento** ([3dblento.com.br](http://www.3dblento.com.br)), aluno de Ciência da Computação da UFMT – Campus Universitário do Araguaia, feito como Trabalho de Conclusão de Curso com orientação do professor Anthony Ferreira La Marca. A visita virtual original está em https://web01.cua.ufmt.br/.

Os créditos de toda a modelagem do campus (prédios, ruas, árvores, texturas) são dele. Aqui o modelo foi só convertido para rodar no navegador e adaptado para o jogo: o campus ficou de noite e as portas dos prédios foram abertas para dar acesso a salas montadas por dentro.

Se você é o autor do modelo e prefere que ele não seja usado aqui, é só me avisar que eu tiro do ar.

## Por que este jogo existe

Fiz este jogo **só por diversão**: pra brincar com o Claude (a IA da Anthropic) e brincar de maneira geral. Foi uma experiência de ver até onde dava pra ir montando um jogo de terror no lugar onde eu estudo.

Não é um projeto comercial, não tem fins lucrativos e não tem nenhuma ligação oficial com a UFMT.

O código foi escrito pelo Claude a partir das minhas ideias e pedidos ao longo de uma conversa: o cenário, a história, os aliens, o que dava medo e o que não dava. A ideia começou como um jogo no estilo *Slender: The Eight Pages* e ganhou vida própria.

## O que tem no jogo

- **O campus de verdade**, com os blocos, ruas, árvores e a Serra Azul com o Cristo no horizonte, a leste-nordeste.
- **142 salas por dentro**: salas de aula com quadro e carteiras, laboratórios de informática, salas de professor, salas de reunião e depósitos. Só dá pra entrar nos prédios pelas portas.
- **Portas que abrem e fecham.** Porta fechada esconde você da vista dos aliens, mas eles também sabem abrir.
- **Aliens que veem e ouvem.** Enxergam a luz da lanterna de longe, escutam você correr e chamam os outros quando te veem.
- **Lugares pra se esconder**: armários nas salas e nos corredores, arbustos e o próprio escuro.
- **Um disco voador** que passa de vez em quando com um holofote varrendo o chão.
- **Rastreador de itens** no topo da tela: uma seta aponta pro item mais perto, com a distância e a sala onde ele está.
- **Som gerado na hora**, sem nenhum arquivo de áudio: trilha, rangidos, gritos e passos.

## Controles

| Tecla | Ação |
|---|---|
| WASD / setas | andar |
| Mouse | olhar (clique na tela para travar o cursor) |
| Shift | correr (faz barulho) |
| C | agachar (silencioso e mais difícil de ver) |
| F | ligar/desligar a lanterna (eles veem a luz de longe) |
| E | pegar item · abrir/fechar porta · entrar/sair do armário |
| G | jogar pedra (faz barulho onde cair e distrai os aliens) |

**Dicas**
- Quando um alien grita, ele vai vir atrás de você. Corra, vire a esquina de um prédio, apague a lanterna e suma no escuro.
- Entrar numa sala e fechar a porta corta a visão deles, mas se um alien viu você entrar, ele vem abrir.
- Num armário você fica quase seguro, a não ser que tenham te visto entrar.
- Uma pedra jogada longe atrai os aliens pro barulho.
- Cuidado com o holofote do disco voador.

## Rodar no próprio computador

Abrir o `index.html` com dois cliques não funciona, porque o navegador bloqueia o carregamento do modelo. Rode um servidor local na pasta do jogo:

```bash
python3 -m http.server 8000
```

E abra `http://localhost:8000` no navegador.

## Como foi feito

- **3D:** [Three.js](https://threejs.org/) r128, com o modelo do campus em glTF comprimido com meshopt.
- **Extração do modelo:** os dados do build Unity WebGL da visita virtual foram lidos com [UnityPy](https://github.com/K0lb3/UnityPy) e convertidos para glTF.
- **Colisão e pisos:** uma grade de 0,5 m calculada a partir dos colisores do projeto original, com até 3 andares por célula.
- **Salas:** atrás de cada porta que dá pra dentro de um prédio, um script monta uma sala retangular com paredes, piso, forro, janelas e mobília de acordo com o tamanho.
- **Aliens:** visão, audição, um medidor de suspeita e caminho mais curto (A*) pela grade de navegação do campus.
- **Áudio:** tudo sintetizado em tempo real com a Web Audio API.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | o jogo |
| `campus.glb` | modelo 3D do campus (de Jefferson N. Bento, convertido) |
| `floors.u8.gz`, `walls.u8.gz`, `interior.bits.gz`, `reach.u8.gz`, `nav.bits.gz`, `furn.bits.gz` | mapas de chão, paredes, móveis e navegação |
| `world.json` | salas, móveis, portas, armários, pontos dos itens e outros dados do mapa |
| `imagens/` | capturas de tela deste README |

---

*Ficção. Qualquer semelhança com luzes estranhas na Serra Azul é mera coincidência.*
