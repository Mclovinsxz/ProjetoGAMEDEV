# Roadmap de evolução — leitura da estratégia proposta

Este documento responde à Fase 0. Ele não executa nada: mede o que a estratégia
proposta custa contra o que o repositório realmente é, e propõe a sequência.

## O achado que muda a estratégia

**A estratégia pede um RPG top-down 3/4. O jogo é um plataforma de vista
lateral.** Isso não é uma diferença de acabamento; é a geometria do jogo.

| | |
| --- | --- |
| Objetos com `PlatformBehavior` | 62 |
| Instâncias nas 5 fases | 935 |
| **Dessas, geometria de plataforma** | **658 (70%)** |

Essas 658 instâncias são chão, plataformas e limites. Existem porque a gravidade
puxa para baixo e o jogador anda para os lados. Em top-down não existe
"plataforma": o chão é o mapa inteiro e a colisão é parede, não piso. Nenhuma
delas é reaproveitável — não por estarem mal feitas, mas porque resolvem um
problema que o top-down não tem.

O mesmo vale para o que construímos em cima: pulo com buffer, coyote time,
câmera com `SmoothCamera`, esticar no ar. São respostas a um jogo lateral.

**Portanto:** "evoluir para top-down" e "preservar cenas, objetos e eventos que
já funcionam" (regra inegociável nº 3) são incompatíveis para as 5 fases. As duas
regras não podem valer ao mesmo tempo. Isso precisa de decisão humana, não de uma
escolha minha.

## O custo de arte, medido

O jogador tem hoje **14 quadros, 1 direção, vista lateral**.

A seção 5 da estratégia pede, para o jogador: idle, caminhada, corrida, ataque
leve, ataque pesado, esquiva, bloqueio, dano, morte, interação e habilidades —
**11 estados, em 8 direções**.

| Item | Tiras | Quadros (estimados) |
| --- | ---: | ---: |
| Jogador (11 estados × 8 direções) | 88 | ~528 |
| 3 tipos de inimigo (5 estados × 8 dir) | 120 | ~600 |
| 1 chefe (7 estados × 8 dir) | 56 | ~336 |
| 8 NPCs (2 estados × 4 dir) | 64 | ~256 |
| **Total** | **328** | **~1720** |

O projeto inteiro tem hoje **302 imagens**. O pedido é da ordem de **cinco a seis
vezes todo o acervo atual**, em um estilo que o projeto não tem, e isso ainda sem
contar os tilesets top-down das cinco regiões.

**Não tenho como produzir isso.** Não desenho pixel art. Posso montar, animar,
cortar spritesheet, posicionar e escrever toda a lógica — mas os 1720 quadros
precisam vir de um artista ou de um pacote licenciado. Essa é a restrição que
manda em todo o resto do plano, e ela já aparecia em `docs/02-CUSTO-PIXEL-ART.md`
numa escala bem menor: 49 imagens a redesenhar travaram a grade de pixel art.

## Ordem obrigatória

Corrigir escala e zoom **antes** de qualquer arte nova. Hoje 375 instâncias estão
em escala não inteira e as fases rodam `ZoomCamera 1.4`. Arte nova renderizada
através disso chega borrada: seria trabalho jogado fora.

## Três caminhos

### A — RPG top-down de verdade

Honesto sobre o que é: um jogo novo que herda o conteúdo. Descarta as 5 fases e a
camada de movimento; preserva as 40 fichas históricas, as 32 perguntas, o áudio,
o mapa, o quiz, a abertura, o fecho e todo o ferramental.

Exige o acervo de arte acima. Prazo governado pelo artista, não pelo código.

### B — RPG de vista lateral

Mantém a geometria, as 658 instâncias e a camada de movimento. Acrescenta sobre
elas quase tudo que a estratégia pede: combate, vida, inimigos com padrão de
ataque, XP, níveis, atributos, inventário, equipamento, missões, NPCs, diálogo
com escolha, loja, save em slots.

Nada disso exige top-down. É um gênero estabelecido, e é o caminho em que o
trabalho já feito continua valendo.

Custo de arte muito menor: sem multiplicar por 8 direções. Jogador com ataque,
dano e morte em vista lateral ≈ 4 tiras novas, não 88.

### C — Fatia vertical top-down ao lado, sem tocar no que existe

A própria seção 18 da estratégia pede uma fatia vertical em Teresina. Construir
**uma cena top-down nova**, isolada, alcançável pelo mapa, sem remover nada.
Prova a perspectiva, o combate e o custo real de arte num escopo pequeno. Se
funcionar e houver artista, vira o caminho A. Se não, o jogo publicado nunca
quebrou.

É o único caminho que respeita simultaneamente as regras 3, 11 e 12 da estratégia
(preservar o que funciona, não comprometer a versão publicada, alterações
pequenas e verificáveis).

## Recomendação

**C agora, e a decisão entre A e B depois da fatia.**

Com uma ressalva que não some: sem artista, nem A nem C passam da prova de
conceito. B é o único caminho que entrega um RPG completo com o acervo que existe.

## Sequência proposta para a fatia (caminho C)

Cada etapa termina com validador, build, teste em tempo de execução e um
commit próprio.

| # | Etapa | Depende de artista? |
| ---: | --- | --- |
| 1 | Corrigir escala e zoom nas 5 fases | Não |
| 2 | Cena top-down nova, vazia, alcançável pelo mapa | Não |
| 3 | Jogador top-down em 4 direções com o sprite atual | Parcial (4 direções mínimas) |
| 4 | Vida, dano, barra de vida | Não |
| 5 | Um inimigo com padrão de ataque, recuo e abertura de defesa | **Sim** |
| 6 | XP, nível, atributos | Não |
| 7 | Inventário e equipamento | Parcial (ícones) |
| 8 | Um NPC com diálogo e uma missão de três etapas | **Sim** |
| 9 | Save em slots com versionamento | Não |
| 10 | Medir desempenho no navegador e decidir A ou B | Não |

As etapas 1, 2, 4, 6, 9 e 10 posso executar inteiras. As 3, 5, 7 e 8 travam no
acervo de arte e precisam da decisão sobre o artista.

## O que não entra

- **Comparação de desempenho entre jogadores** exige servidor. O progresso hoje é
  gravado no navegador do próprio aluno. Sem backend não há comparação, e montar
  backend não é evolução do jogo.
- **Ciclo dia/noite, clima, fauna e rotinas de NPC** antes de existir combate e
  missão. São acabamento de um mundo que ainda não tem o que fazer dentro dele.
