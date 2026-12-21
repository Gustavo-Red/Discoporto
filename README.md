# Discoporto

Jogo de terror em primeira pessoa que roda no navegador, ambientado à noite no Campus Universitário do Araguaia (UFMT), em Pontal do Araguaia / Barra do Garças - MT.

Às 23h47 uma luz desce da Serra Azul, a energia do campus cai e o portão eletrônico trava com você do lado de dentro. Aliens altos e magros começam a andar entre os blocos. Para sair, você precisa achar 8 itens espalhados pelo campus, que mudam a cada partida, sem ser pego.

**▶ Jogar:** https://gustavo-red.github.io/discoporto/ (funciona melhor no computador, com fone de ouvido)

---

## ⚠️ Sobre o modelo 3D do campus

**O modelo 3D do campus não foi feito por mim.**

Ele vem do projeto **"UFMT Campus Araguaia Visita 3D"**, desenvolvido por **Jefferson N. Bento** ([3dblento.com.br](http://www.3dblento.com.br)), aluno de Ciência da Computação da UFMT – Campus Universitário do Araguaia, com orientação do professor Anthony Ferreira La Marca, como Trabalho de Conclusão de Curso. A visita virtual original está em https://web01.cua.ufmt.br/.

Os créditos de todo o trabalho de modelagem do campus (prédios, ruas, árvores, texturas) são dele. Aqui o modelo foi só convertido para rodar no navegador e adaptado para o jogo: as portas de algumas salas foram abertas e o campus ficou de noite.

Se você é o autor do modelo e prefere que ele não seja usado aqui, é só me avisar que eu tiro do ar.

## Por que este jogo existe

Fiz este jogo **só por diversão**: pra brincar com o Claude (a IA da Anthropic) e brincar de maneira geral. Foi uma experiência de ver até onde dava pra ir montando um jogo de terror no lugar onde eu estudo.

Não é um projeto comercial, não tem fins lucrativos e não tem nenhuma ligação oficial com a UFMT.

O código foi escrito pelo Claude a partir das minhas ideias e pedidos ao longo de uma conversa: o cenário, a lenda, os aliens, o que dava medo e o que não dava.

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

**Dicas:** quando um alien grita, ele vai vir atrás de você. Corra, vire a esquina de um prédio, apague a lanterna e se esconda: num armário, no meio dos arbustos ou agachado no escuro. Cuidado com o holofote do disco voador.

## Rodar no próprio computador

Abrir o `index.html` com dois cliques não funciona (o navegador bloqueia o carregamento do modelo). Rode um servidor local na pasta do jogo:

```bash
python3 -m http.server 8000
```

E abra `http://localhost:8000` no navegador.

## Como foi feito

- [Three.js](https://threejs.org/) para o 3D, com o modelo do campus em glTF comprimido (meshopt).
- Colisão, pisos, portas e caminhos dos aliens calculados a partir dos colisores do projeto original.
- Aliens com visão, audição e caminho mais curto (A*) pela grade do campus.
- Trilha sonora e efeitos gerados em tempo real com a Web Audio API, sem nenhum arquivo de áudio.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | o jogo |
| `campus.glb` | modelo 3D do campus (de Jefferson N. Bento, convertido) |
| `floors.u8.gz`, `walls.u8.gz`, `interior.bits.gz`, `reach.u8.gz`, `nav.bits.gz`, `furn.bits.gz` | mapas de chão, paredes, móveis e navegação |
| `world.json` | salas, móveis, portas, armários, pontos dos itens e outros dados do mapa |

---

*Ficção. Qualquer semelhança com luzes estranhas na Serra Azul é mera coincidência.*
