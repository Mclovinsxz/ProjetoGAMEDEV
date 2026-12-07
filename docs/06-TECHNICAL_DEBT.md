# Dívida técnica

Em `c66e3a0`. Ordenada por quanto custa deixar como está.

## 1. Escala não inteira e zoom não inteiro — alta

375 das 910 instâncias com tamanho customizado estão em escala não inteira, e as
fases rodam `ZoomCamera 1.4`. Ambos reamostram o sprite: a imagem chega à tela
borrada, e nenhuma melhoria de arte sobrevive a isso.

**Consequência:** redesenhar assets antes de corrigir a escala é trabalho jogado
fora. A correção vem primeiro.

**Custo:** reposicionar e redimensionar instâncias cena a cena, e escolher um
zoom inteiro, o que muda o enquadramento de todas as 5 fases.

## 2. 81 recursos com barra invertida no nome — média

Nomes como `assets\player_1_idle_1.png`, herdados de edição no Windows.
Funcionam: no GDevelop a referência é pelo **nome** do recurso, e o nome é uma
string opaca. Mas são frágeis a ferramentas que tratem o nome como caminho.

**Custo:** renomeação mecânica. Toda referência precisa mudar junto, em uma só
operação. `tools/comparar_build.py` prova depois que nada mudou de comportamento.

## 3. Áudio pesa 19,3 MB para 15 arquivos — média

38% do build para 5% dos recursos. Não medido quanto a bitrate nesta auditoria.

**Custo:** medir, reencodar, comparar à escuta. Risco baixo.

## 4. Nome de cena inconsistente — baixa

`fase_plataforma_Campo_Maior`, `fase_plataforma_São Raimundo Nonato`,
`tela inicial`, `pre_Select_Fase_SRN`. Maiúsculas, espaços e acentos misturados.
Funcionam; o validador cobre toda troca de cena escrita como literal.

**Custo:** renomear exige atualizar toda troca de cena. Ganho só de legibilidade.

## 5. Desbalanceamento do quiz — baixa

São Raimundo Nonato tem 8 perguntas; as outras quatro, 6. A marca cheia é 600
para todas, então as 2 perguntas extras não valem pontos. Funciona, mas é
arbitrário.

**Custo:** escrever 2 perguntas para cada uma das outras quatro cidades. É
trabalho de conteúdo histórico, não de código.

## Não é dívida

**Os 20 avisos de arquivos duplicados.** São quadros de animação repetidos de
propósito — bandeira do checkpoint, repouso do jogador, ícone do quiz, garrafa do
minigame aquático. São pausas na animação. Fundi-los faria o artista alterar dois
quadros ao editar um. `--estrito` na CI só faz sentido depois de o validador
aprender a distinguir pausa de animação de duplicata de verdade.

**8 objetos sem instância** no minigame aquático: criados por evento.
