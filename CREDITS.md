# Créditos e atribuição

O catálogo combina dados de dispositivos de snapshots específicos dos projetos
abaixo. `ATTRIBUTION.json` identifica a origem de cada PID e, para imagens,
relaciona o PNG distribuído ao SVG-fonte e à origem upstream. Os textos integrais
das licenças estão em `LICENSES/upstream/`.

| Fonte | Snapshot upstream | Licença | Conteúdo utilizado |
| --- | --- | --- | --- |
| [Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor/tree/2c90c5c0b35dce82df7c3b0258453d1f63767e13/) | `2c90c5c0b35dce82df7c3b0258453d1f63767e13` | GPL versão 3 | Identificadores e registros de dispositivos |
| [HeadsetControl](https://github.com/Sapd/HeadsetControl/tree/daba7f23f2a831d7c12ed0607d55abdec5b1de40/) | `daba7f23f2a831d7c12ed0607d55abdec5b1de40` | GPL versão 3 | Identificadores e registros de headsets |
| [ckb-next](https://github.com/ckb-next/ckb-next/tree/e22eaf2fba7f93764b4c6d4413bb83eeca75d10a/) | `e22eaf2fba7f93764b4c6d4413bb83eeca75d10a` | GPL versão 2 | Dados de dispositivos |
| [VIA keyboards](https://github.com/the-via/keyboards/tree/9a9b0e35ebf2987eea28e195108d9c30ca495a32/) | `9a9b0e35ebf2987eea28e195108d9c30ca495a32` | GPL versão 3 | Dados de teclados e diagramas SVG derivados |
| [libratbag](https://github.com/libratbag/libratbag/tree/f77322f9c8fa3d6ef27685628a5bed8080954ac9/) | `f77322f9c8fa3d6ef27685628a5bed8080954ac9` | MIT | Identificadores e registros de dispositivos |
| [OpenRazer](https://github.com/openrazer/openrazer/tree/d2ef6275b0a4b8accc30df10993dd0c2ed7f26dd/) | `d2ef6275b0a4b8accc30df10993dd0c2ed7f26dd` | GPL versão 2 | Dados de dispositivos |
| [Piper](https://github.com/libratbag/piper/tree/dfc32be18ffa392b269ab42d472562c7e3606f2f/) | `dfc32be18ffa392b269ab42d472562c7e3606f2f` | GPL versão 2 | Imagens SVG e PNG derivados |
| [usbids](https://github.com/usbids/usbids/tree/ccc5a57d84913b05486abf86696d36f7574ba483/) | `ccc5a57d84913b05486abf86696d36f7574ba483` | GPL versão 3 | Identificadores USB |

Quatro registros de origem Harkness foram preparados localmente. A atribuição
os identifica como `Harkness-local`; não publica caminhos internos nem código
do aplicativo. Esses registros não recebem uma licença geral neste repositório.

## Imagens

Os metadados de cada imagem declaram GPL versão 2 ou GPL versão 3. Os PNGs são
renderizações dos SVGs correspondentes, mantidos em
`third_party/image_sources/`. Para as imagens Piper, a origem aponta ao SVG
upstream; para os diagramas VIA, aponta ao JSON de layout usado como referência.
Os links estão fixados nos snapshots acima. Os avisos integrais aplicáveis estão
em `LICENSES/upstream/piper.txt` e `LICENSES/upstream/keyboards.txt`.

Este inventário é atribuição por origem, não uma licença abrangente para o
catálogo. Cada conteúdo de terceiro permanece sujeito aos termos de sua licença.
O aviso MIT de `libratbag.txt` é mantido integralmente, inclusive o contato
público do titular dos direitos, conforme a licença exige.
