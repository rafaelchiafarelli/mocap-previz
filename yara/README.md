# Yara: teste de visual para HQ

Teste para descobrir se dá para fazer quadros de HQ da Yara sem desenhar à mão: cena 3D no Blender, acabamento de tinta por script.

## Pastas

- `cenas/yara_close_v2.blend`: close da Yara no capacete (Blender 5.2.2, Cycles). Abra e aperte F12.
- `scripts/close_cena.py`: gera a cena do close do zero, a partir da malha base do MPFB2.
- `scripts/tinta.py`: aplica traço, tons e hachura sobre o render.
- `scripts/rascunho_pagina.py`: rascunho 2D da página de 5 quadros (SVG).
- `imagens/`: renders, versão com tinta, comparações e o rascunho da página.

## Como rodar

```bash
pip install bpy==5.2.2 opencv-python-headless numpy

# malha e targets do MPFB2 (licença CC0)
git clone --depth 1 https://github.com/makehumancommunity/mpfb2.git
export MPFB_DATA=$PWD/mpfb2/src/mpfb/data

cd yara/scripts
python3 close_cena.py 1560 768 90 ../imagens/close.png ../cenas/close.blend
python3 tinta.py ../imagens/close.png ../imagens/close_pontos.json ../imagens/close_tinta.png
```

`close_cena.py` grava, junto do render, um `_pontos.json` com a posição dos olhos e da boca na imagem. O `tinta.py` usa esses pontos para manter os olhos e a boca mais próximos do render.

Sem placa de vídeo, o render em 1560 × 768 com 90 amostras leva uns 6 minutos.

## Página de teste

Ficha da página (câmeras, luz, paleta, objetos de cada quadro): [Yara na cabine](https://claude.ai/artifact/MGSre9rTJyfFvHrResFE9b).

Ordem: quadro 5 (lista), quadro 4 (close), depois o resto, só se o close convencer.

## Pendências

- Pele lisa demais na versão com tinta: faltam marcas (olheira, pinta, cicatriz).
- Sobrancelhas serrilhadas na tinta.
- Capacete novo demais: riscos, adesivo, nome dela.
- Fundo da cabine vazio.
- Próximo teste difícil: um rosto sem capacete, falando (Erik ou Cristiano).
