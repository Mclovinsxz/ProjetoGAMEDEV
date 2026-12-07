# Funcionalidades existentes

O que está no jogo hoje, verificado em tempo de execução com o jogo rodando, não
por leitura de código. Compilar não prova funcionamento.

## Funciona

| Sistema | Onde | Verificado |
| --- | --- | --- |
| Menu principal | `tela inicial` | Jogar, Continuar, Configuração, Como jogar, Sair |
| Cinemática de abertura | `abertura` | 7 painéis, narração digitada, Ken Burns, Enter/Pular |
| Mapa de seleção | `tela_mapa_selecao_cidade` | Libera cidades em cadeia, mostra pontos e troféus |
| Fase de plataforma | 5 cenas | Movimento, pulo com buffer de 0,15 s, coyote time 0,25 s |
| Animação do jogador | `externalEvents/plataforma_animacao_player` | idle/run/jump, espelhamento, esticar no ar |
| Câmera e cenário | `externalEvents/plataforma_camera_e_cenario` | Nuvens em deriva, paralaxe a 1/3 da câmera |
| Caixas de informação | 5 fases | 8 por cidade, diálogo Yarn, contador em tela |
| Checkpoints | 5 fases | Meio e final; o final exige as 8 caixas |
| Killzone e respawn | 5 fases | Som de queda com `Once` |
| Quiz | `quiz_game` | 32 perguntas, sorteio, explicação por alternativa |
| Pontuação e troféus | `quiz_game`, mapa, `final` | 100 pts/acerto, melhor marca por cidade |
| Progressão persistente | storage `progresso` | Sobrevive a recarregar a página |
| Minigame escavação | `minigame_escavacao` | Top-down, artefatos |
| Minigame aquático | `aquatico` | Navegação, contador de vidas |
| Minigame point-and-click | `minigame_clickpoint_teresina` | Polo cerâmico |
| Tela de configuração | `tela de configuração` | Volume 0–100 em passos de 10, persistido |
| Tela de instruções | `tela de instrução` | Controles reais e laço do jogo |
| Saída protegida da fase | `externalEvents/plataforma_controles_e_transicoes` | Dois Esc com aviso |
| Fecho do jogo | `final` | 4 painéis, resultado das 5 cidades |

## Conteúdo histórico

| | |
| --- | --- |
| Ramos de informação | 8 por cidade × 5 cidades = **40** |
| Perguntas de quiz | **32** (6 por cidade, 8 em São Raimundo Nonato) |
| Explicações por alternativa | 4 por pergunta |

Este é o ativo mais caro do projeto e o que menos depende de tecnologia.

## Não existe

Varredura por termo em todas as cenas e eventos externos. Os poucos acertos são
falsos positivos, identificados ao lado.

| Pedido | Situação |
| --- | --- |
| Vida / HP do jogador | **Não existe.** `vidas` só no minigame aquático |
| Dano, ataque, combate | **Não existe** |
| Inimigos | **Nenhum.** `Monumentos_Soldados` é um monumento, não um inimigo |
| NPCs interativos | **Nenhum** |
| Inventário, itens, equipamento | **Não existe.** `item` casa com `box_item_coletar` |
| XP, níveis, atributos | **Não existe.** `xp` casa com `explicacao`; `level` com `level_concluido.wav` |
| Habilidades, árvore de habilidades | **Não existe** |
| Missões, diário, escolhas de diálogo | **Não existe** |
| Crafting | **Não existe.** `craft` casa com `Minecraft.ttf` |
| Loja, economia | **Não existe** |
| Ciclo dia/noite, clima | **Não existe** |
| Save em slots, autosave, versionamento | **Não existe.** O storage guarda progresso e volume |
| Movimento em 8 direções | **Não existe.** O jogador tem 1 direção, lateral |

## Dívida conhecida e deliberada

- **20 avisos do validador**: arquivos idênticos byte a byte que são quadros de
  animação repetidos de propósito (pausas). Fundi-los faria o artista alterar
  dois quadros ao editar um.
- **8 objetos sem instância** no minigame aquático: criados por evento em tempo
  de execução.
