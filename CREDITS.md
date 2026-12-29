# Créditos e atribuição

O catálogo combina dados de dispositivos de snapshots específicos dos projetos
abaixo. `ATTRIBUTION.json` identifica a origem de cada PID e, para imagens,
relaciona o PNG distribuído ao arquivo de origem e ao autor. Os textos integrais
das licenças estão em `LICENSES/upstream/`.

| Fonte | Snapshot upstream | Licença | Conteúdo utilizado |
| --- | --- | --- | --- |
| [Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/2c90c5c0b35dce82df7c3b0258453d1f63767e13/) | `2c90c5c0b35dce82df7c3b0258453d1f63767e13` | GPL versão 3 | Identificadores e registros de dispositivos |
| [HeadsetControl](https://github.com/Sapd/HeadsetControl/tree/daba7f23f2a831d7c12ed0607d55abdec5b1de40/) | `daba7f23f2a831d7c12ed0607d55abdec5b1de40` | GPL versão 3 | Identificadores e registros de headsets |
| [ckb-next](https://github.com/ckb-next/ckb-next/tree/e22eaf2fba7f93764b4c6d4413bb83eeca75d10a/) | `e22eaf2fba7f93764b4c6d4413bb83eeca75d10a` | GPL versão 2 | Dados de dispositivos e imagens derivadas |
| [VIA keyboards](https://github.com/the-via/keyboards/tree/9a9b0e35ebf2987eea28e195108d9c30ca495a32/) | `9a9b0e35ebf2987eea28e195108d9c30ca495a32` | GPL versão 3 | Dados de teclados e diagramas SVG derivados |
| [libratbag](https://github.com/libratbag/libratbag/tree/f77322f9c8fa3d6ef27685628a5bed8080954ac9/) | `f77322f9c8fa3d6ef27685628a5bed8080954ac9` | MIT | Identificadores e registros de dispositivos |
| [OpenRazer](https://github.com/openrazer/openrazer/tree/d2ef6275b0a4b8accc30df10993dd0c2ed7f26dd/) | `d2ef6275b0a4b8accc30df10993dd0c2ed7f26dd` | GPL versão 2 | Dados de dispositivos |
| [OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB/-/tree/a4d6ce27d8c031390cefa133e18d0257e3b898f2/) | `a4d6ce27d8c031390cefa133e18d0257e3b898f2` | GPL versão 2 ou posterior | Zonas de luz, número de LEDs e tamanho das matrizes |
| [Polychromatic](https://github.com/polychromatic/polychromatic/tree/9baaec5e5e210955e0cdc332b26b52e04146fe06/) | `9baaec5e5e210955e0cdc332b26b52e04146fe06` | GPL versão 3 | Imagens SVG e PNG derivados |
| [Piper](https://github.com/libratbag/piper/tree/dfc32be18ffa392b269ab42d472562c7e3606f2f/) | `dfc32be18ffa392b269ab42d472562c7e3606f2f` | GPL versão 2 | Imagens SVG e PNG derivados |
| [usbids](https://github.com/usbids/usbids/tree/ccc5a57d84913b05486abf86696d36f7574ba483/) | `ccc5a57d84913b05486abf86696d36f7574ba483` | GPL versão 3 | Identificadores USB |
| [OpenMouse protocol](https://unpkg.com/@openmouse/protocol@0.88.0/) | versão `0.88.0` do pacote npm | AGPL versão 3 ou posterior | Especificações de três identificadores |
| [Wikipedia, "List of Logitech products"](https://en.wikipedia.org/w/index.php?title=List_of_Logitech_products&oldid=1384625181) | revisão `1384625181` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Botões e DPI de mouses Logitech |

Os identificadores de alguns microfones vieram de páginas públicas, citadas uma a uma em
`ATTRIBUTION.json` com a origem `web`. Delas só foram usados o identificador e o nome do produto.

Quatro registros de origem Harkness foram preparados localmente. A atribuição
os identifica como `Harkness-local`; não publica caminhos internos nem código
do aplicativo. Esses registros não recebem uma licença geral neste repositório.

## Especificações

Os valores de `especificacoes.json` vêm do libratbag, do OpenRazer, do ckb-next, do OpenMouse
e da Wikipedia. Cada valor indica a fonte. Os da Wikipedia foram escritos pelos
[autores do artigo](https://en.wikipedia.org/w/index.php?title=List_of_Logitech_products&action=history),
convertidos da tabela para JSON e ligados aos PIDs à mão. Continuam sob a CC BY-SA 4.0.

As zonas de luz e os efeitos vêm do OpenRGB, do OpenRazer, do ckb-next, do VIA keyboards, do libratbag
e do OpenMouse. Só foram usados fatos: quais zonas existem, quantos LEDs têm e que efeitos o programa oferece.
Para seis aparelhos que essas fontes não descrevem, a informação foi lida no
[manual do Logitech G635](https://www.manualslib.com/manual/1567429/Logitech-G635.html) e nas páginas do
[Logitech G733](https://logitechg.com/en-sa/products/gaming-audio/g733-rgb-wireless-headset.html), do
[FIFINE A8](https://fifinemicrophone.com/collections/microphones/products/fifine-ampligame-a8-microphone),
do [AM8](https://fifinemicrophone.com/collections/microphones/products/fifine-ampligame-am8-microphone),
do [HT6](https://fifinemicrophone.com/collections/headsets/products/fifine-ampligame-ht6-wireless-headset) e do
[Razer Seiren V3 Chroma](https://www.razer.com/streaming-microphones/razer-seiren-v3-chroma). Nenhum texto foi copiado.

As funções de headsets e controles vêm do HeadsetControl (GPL-3.0), do driver do Linux (GPL-2.0-or-later) e do
SDL (Zlib). O áudio dos microfones, o Logitech H390 e o F710 foram lidos nas páginas e nos manuais da Samson,
HyperX, Shure, Audio-Technica, RØDE, Razer e Logitech. Só foram usados fatos, e cada valor traz o endereço da fonte.
O que a própria marca informa de formas diferentes ficou de fora.

## Imagens

Cada PNG é uma versão reduzida de um arquivo mantido em `third_party/image_sources/`.
`ATTRIBUTION.json` liga cada PNG ao arquivo de origem, à licença e ao autor.

- **Piper** (GPL versão 2): desenhos de mouses. As linhas de legenda foram retiradas.
- **Polychromatic** (GPL versão 3): desenhos de aparelhos Razer.
- **ckb-next** (GPL versão 2): contornos de mouses Corsair e desenhos de teclados
  gerados a partir da posição das teclas em `src/gui/keymap.cpp`.
- **VIA keyboards** (GPL versão 3): desenhos gerados a partir do layout de cada teclado.
- **Harkness** (CC BY 4.0): 106 desenhos 2D feitos do zero para 136 modelos, em
  `third_party/image_sources/harkness/`. Não contêm fotos. As logos de Razer,
  Corsair, Logitech, Apple e Dell vêm do Simple Icons 13.21.0 (CC0 1.0); as do G602, do G910, da Darmoshark e da
  ATK foram traçadas sobre fotos de consulta. As logos pertencem aos seus donos e não fazem parte da licença.

Os 30 WebP de `images/realistas/` são do Harkness (CC BY 4.0), calculados das formas dos seus desenhos 2D, sem uso de fotos.

## Modelos 3D

Os 22 modelos de `models/` estão sob a CC BY 4.0. O do Redragon M719RGB-PRO segue o crédito indicado em `recursos.json`.
As malhas dos outros 21 foram geradas por IA no Tripo v3.1, a partir de vistas de referência, e separadas em peças pelo
Harkness. As fotos consultadas não são distribuídas. As logos pertencem aos seus donos.

Este inventário é atribuição por origem, não uma licença abrangente para o
catálogo. Cada conteúdo de terceiro permanece sujeito aos termos de sua licença.
O aviso MIT de `libratbag.txt` é mantido integralmente, inclusive o contato
público do titular dos direitos, conforme a licença exige.
