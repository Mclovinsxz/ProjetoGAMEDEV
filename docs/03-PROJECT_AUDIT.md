# Auditoria técnica — Fase 0

Levantamento do repositório em `c66e3a0`, medido pelas ferramentas do próprio
projeto e por varredura dos arquivos. Nenhum número aqui é estimativa.

## Identificação

| | |
| --- | --- |
| Motor | GDevelop 5, formato dividido (cena por arquivo) |
| Arquivo principal | `ProjetoGameDEv4.json` |
| Nome no projeto | Piauí — Crônicas do Tempo |
| Perspectiva | **Lateral (plataforma 2D)** |
| Exportação | HTML5, 50,9 MB |
| CI | GitHub Actions: integridade + build a cada push |
| Ponto estável | commit `c66e3a0` em `origin/main` |

## Escala

| | |
| --- | --- |
| Cenas | 20 |
| Eventos (todas as cenas) | 591 |
| Eventos em `externalEvents/` | 63 |
| Objetos declarados nas cenas | 498 |
| Objetos globais | 9 |
| Instâncias posicionadas | 1169 |
| Extensões | 10 |
| Recursos declarados | 331 (302 imagem, 15 áudio, 8 fonte, 6 json) |
| Variáveis globais | 7 |

Peso em disco: 29,6 MB de imagem, 19,3 MB de áudio, 0,7 MB de fonte.

## Cenas, por volume de lógica

| Cena | Eventos | Objetos | Instâncias |
| --- | ---: | ---: | ---: |
| `tela_mapa_selecao_cidade` | 72 | 12 | 13 |
| `aquatico` | 64 | 27 | 22 |
| `quiz_game` | 53 | 15 | 17 |
| `fase_plataforma_parnaiba` | 44 | 65 | 186 |
| `final` | 40 | 10 | 10 |
| `fase_plataforma_Campo_Maior` | 38 | 49 | 139 |
| `fase_plataforma_oeiras` | 38 | 53 | 210 |
| `fase_plataforma_São Raimundo Nonato` | 38 | 64 | 264 |
| `fase_plataforma_teresina` | 38 | 43 | 136 |
| `minigame_clickpoint_teresina` | 32 | 47 | 54 |
| `abertura` | 23 | 13 | 13 |
| `minigame_escavacao` | 23 | 23 | 34 |
| 5 telas `pre_Select_Fase_*` | 11–15 | 10 | 7–10 |
| `tela inicial` | 10 | 7 | 7 |
| `tela de configuração` | 7 | 9 | 9 |
| `tela de instrução` | 1 | 11 | 11 |

Todas as 20 cenas são alcançáveis; nenhuma órfã. A cena inicial é `tela inicial`.

## Comportamentos em uso

| Ocorrências | Comportamento |
| ---: | --- |
| 62 | `PlatformBehavior::PlatformBehavior` |
| 2 | `PlatformBehavior::PlatformerObjectBehavior` |
| 2 | `AutoTyping::AutoTyping` |
| 1 | `TopDownMovementBehavior` (só no minigame de escavação) |
| 1 | `BehaviorRemapper::RemapForTopdown` (idem) |
| 1 | `DynamicWater::DynamicWaterBody` |
| 1 | `AdvancedJump` |
| 1 | `SmoothCamera` |

**Isto define a perspectiva do jogo.** 62 objetos carregam `PlatformBehavior`:
são chão, plataformas e limites. Existem porque a gravidade puxa para baixo e o
jogador anda para os lados.

## O jogador

| | |
| --- | --- |
| Objeto | `player`, global, Sprite 100×100 |
| Animações | `idle` (7 quadros), `run` (6), `jump` (1) — **14 quadros no total** |
| Direções | **1** (lateral, virada à direita; o espelhamento é por `FlipX`) |
| Comportamentos | `PlatformerObject`, `AdvancedJump`, `SmoothCamera` |

## Armazenamento

`ReadNumberFromStorage` em 22 pontos, `EcrireFichierExp` em 14. Dois contêineres:

- `config` — `volume`, `salvo`
- `progresso` — `teresina`, `oeiras`, `parnaiba`, `campo_maior`, `srn` e
  `pontos_<cidade>`

Grava no navegador do aluno (localStorage, via a camada do GDevelop). Não há
servidor, slots, versionamento de save nem autosave.

## Verificação disponível

| Ferramenta | O que faz |
| --- | --- |
| `tools/validar_projeto.py` | Integridade referencial. 25 casos de teste próprios |
| `tools/conferir_build.py` | Confere que todas as cenas compilaram |
| `tools/comparar_build.py` | Prova que um refactor não mudou comportamento |
| `tools/tirar_print.mjs` | Captura de cena em navegador sem tela |
| `tools/normalizar_assets.py` | Deduplicação e limpeza de assets |

Estado em `c66e3a0`: validador aprovado com 20 avisos, 25/25 testes, build
íntegro.
