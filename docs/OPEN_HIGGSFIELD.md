# Open Higgsfield: o que serve para o edin

Pesquisa de 2026-12-04, a partir de um Reel que apresentou o projeto. O que é, o que cabe nesta máquina e o que
vale copiar do jeito dele de trabalhar. **Nada disso está implementado ainda**: é roteiro (ver item 13 do
[FERRAMENTAS.md](FERRAMENTAS.md)).

## O que é

- Repositório: [mojomast/open-higgsfield-skills](https://github.com/mojomast/open-higgsfield-skills). Projeto
  da comunidade (saiu de um desafio do ComfyUI para recriar o Higgsfield em código aberto), **não oficial** e
  sem ligação com o Higgsfield.
- 37 skills de agente (Claude Code, Codex, Cursor e outros) que mandam workflows para um servidor **ComfyUI**.
  Uma skill orquestradora (`video-director`) recebe uma frase e dirige o vídeo inteiro: história, planos,
  quadros-chave, animação, voz, música, legenda e montagem.
- Não paga crédito, mas precisa de GPU: tier `draft` 16 GB, `standard` 24 GB, `max` 40 GB de VRAM (ou Google
  Colab / ComfyUI hospedado). Os pesos não vêm no repositório (o download completo passa de ~90 GB) e, segundo o
  próprio projeto, a maioria dos workflows ainda não foi testada de ponta a ponta.

## Modelos que ele usa

| Papel | Modelo | Licença (conferir no model card antes de usar comercialmente) | Cabe na RTX 4050 6 GB? |
|---|---|---|---|
| Quadros-chave (fotos) | FLUX Klein | ver model card | a testar; hoje o edin usa SDXL + Lightning |
| Foto para vídeo, áudio para vídeo | LTX-2.x (2.3 e 2.5) | LTX-2 Community License, **não aprovada pela OSI**, com teto de receita | não sem streaming por bloco; ver a linha do LTX em [VIDEO_IA.md](VIDEO_IA.md) |
| Edição de imagem | Qwen-Image-Edit 2511 | ver model card | não (modelo grande) |
| Juiz de imagem e de efeito | Qwen3-VL 8B | ver model card | talvez em 4 bits; a testar |
| Câmera nomeada sobre uma foto | Wan 2.1/2.2 Fun Camera, Wan ATI | Apache 2.0 (Wan) | **o 1.3B pede ~8 a 12 GB**: candidato a caber com o streaming por bloco do `video_worker.py`; o 14B (24 GB+) não |
| Vídeo guiado por pose/profundidade | Wan Fun Control, VACE | Apache 2.0 (Wan) | 24 GB+ no tier dele; versão 1.3B a testar |
| Resto | SeedVR2 (upscale), ACE-Step (música), Chatterbox (voz), Whisper, BiRefNet (recorte), DWPose | ver cada model card | BiRefNet (2 a 4 GB) cabe |

## O que vale copiar (cabe no edin sem GPU nova)

1. **Juiz de quadro-chave antes de animar** (`still-qa`). Hoje a regra é "gere 4 e abra todas". Dá para
   automatizar a triagem: mão deformada, pessoa duplicada, rosto pequeno estranho, enquadramento. Só a foto
   aprovada vai para o `edin animar` (que custa ~4,5 min por clipe).
2. **Juiz de plano e de continuidade** (`shot-qc`, `continuity-check`). Depois de cada clipe: mesma pessoa e
   roupa do plano anterior, sentido de tela, tamanho de plano mudou, salto de brilho. Encaixa como passo novo do
   agente `critico-de-edicao` e reaproveita as métricas que o `VIDEO_IA.md` já mede (tremido, salto inicial).
3. **Encadear planos pelo último quadro.** O próximo clipe parte do último quadro do anterior. O `VIDEO_IA.md`
   já sugere isso para passar de 5 s; vale virar opção do `--lote` (`"continua_de": "id_anterior"`).
4. **Manifesto retomável com teto.** Cada prompt, seed, modelo e custo num JSON que permite retomar, com limite
   de tentativas e de minutos de GPU. O `edin_animar.json` já guarda quase tudo; falta o teto e o "pular o que
   já está pronto" no lote.
5. **Roteamento por tipo de plano.** Uma tabela "tipo de plano -> ferramenta" (ele tem 70 rotas num
   `routing.md`). No edin: pessoa com ação = `edin animar`; aérea ou detalhe = foto + `edin-foto3d.js`; tela de
   app = kit HTML sem zoom; câmera nomeada = presets do `higgsfield-camera.md`.
6. **Câmera nomeada como parâmetro** (`MOVES: "arc-left-45"`, orbit, dolly, crane). O kit HTML já faz isso em
   código; se um dia entrar o Wan Fun Camera, usar os mesmos ids do `higgsfield-camera.md` para não ter dois
   vocabulários.

## Quando usar o Open Higgsfield de verdade

- **Ângulos de IA sobre filmagem real de pessoa falando** (skill `camera-dinamica`): é o backend grátis no lugar
  dos créditos do Higgsfield, **desde que haja um ComfyUI com 16 GB ou mais** (Colab serve). Rosto visível =
  `control-to-video` guiado pela pose do trecho original; sem boca visível = `camera-control` a partir do quadro
  central.
- **Nesta máquina (6 GB), não.** O padrão continua sendo tudo local: `edin animar` (FastWan/Wan 2.2 5B) para
  movimento de pessoa e o kit HTML para câmera.
- Antes de qualquer uso comercial: ler a licença de cada modelo (o LTX-2 tem licença comunitária com teto).

## Fontes

- Repositório: https://github.com/mojomast/open-higgsfield-skills
- Resumo do pacote (skills, tiers, modelos): https://skillsllm.com/skill/open-higgsfield-skills
