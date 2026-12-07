# Inventário de recursos

331 recursos declarados, 50,3 MB em disco. Medido em `c66e3a0`.

| Tipo | Quantidade | Peso |
| --- | ---: | ---: |
| Imagem | 302 | 29,6 MB |
| Áudio | 15 | 19,3 MB |
| Fonte | 8 | 0,7 MB |
| JSON (diálogo Yarn) | 6 | 0,0 MB |

Recursos declarados sem uso: **0**. Arquivos em disco sem recurso declarado: **0**.

## Organização

`assets/` é hierárquico por cidade e minigame; `comum/` guarda o que mais de uma
cena usa. `referencias/` tem fotografia e arte-fonte **fora** do sistema de
recursos — não entra no build. `assets/reserva/` idem, para arte não conectada.

## Grade de pixel art

Levantado em `docs/02-CUSTO-PIXEL-ART.md` e reconfirmado agora:

| | |
| --- | --- |
| Instâncias com tamanho customizado | 910 |
| **Dessas, em escala não inteira** | **375 (41%)** |

Escala não inteira reamostra o sprite e destrói a nitidez do pixel. Some-se o
`ZoomCamera 1.4` das fases, que é fator não inteiro aplicado a tudo.

Das 347 imagens usadas como quadro de sprite:

| Classificação | Quantidade | O que fazer |
| --- | ---: | --- |
| Já na escala | 136 (39%) | Manter |
| Redutíveis | 162 (46%) | *Nearest* + ajuste de paleta |
| Precisam ser redesenhadas | 49 (14%) | Fotografia e vetor — reduzir não vira pixel art |

A fonte dos 49 está em `referencias/`, de propósito, para servir de base.

## O jogador, em detalhe

| | |
| --- | --- |
| Quadro | 100×100 px |
| `idle` | 7 quadros (2 pares idênticos: pausas) |
| `run` | 6 quadros |
| `jump` | 1 quadro |
| **Total** | **14 quadros, 1 direção, vista lateral** |

## Áudio

15 arquivos, 19,3 MB — 38% do peso do build para 5% dos recursos. Nenhum foi
analisado quanto a bitrate ou duração nesta auditoria; é candidato a ganho rápido
de peso sem perda perceptível, mas exige medir antes.

## Classificação pedida (manter / melhorar / substituir / criar)

Com o escopo **atual** do jogo:

| Classe | Quantidade | Observação |
| --- | ---: | --- |
| Manter | 136 | Já na grade |
| Melhorar | 162 | Redução com retoque |
| Substituir | 49 | Redesenho, depende de artista |
| Criar | 0 | Nada falta para o jogo que existe |

A linha "Criar" só deixa de ser zero quando o escopo muda. Quanto ela passa a
valer sob o pedido de RPG top-down está em `docs/07-EVOLUTION_ROADMAP.md`.
