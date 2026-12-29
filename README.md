# HarknessHIDLib

Catálogo declarativo de perfis HID para o Harkness. Este repositório contém
somente dados e documentação da biblioteca; não contém o código-fonte do
aplicativo.

## Conteúdo

- `index.json`: índice e hashes dos perfis (schema 2).
- `profiles/`: 980 perfis com 1.129 identificadores USB de 46 fabricantes, em
  uma pasta com o nome de cada modelo.
- `especificacoes.json`: DPI, botões e taxa de resposta de 268 dos 394 mouses, e zonas
  de luz de 504 modelos de todos os tipos. Também as funções de 35 headsets e controles e o
  áudio de 25 microfones, contados por identificador USB.
- `images/`: 248 imagens PNG, usadas por 417 modelos.
- `images/realistas/`: desenhos 2D realistas de 30 mouses, em WebP. `recursos.json` liga cada um aos seus modelos.
- `models/` e `recursos.json`: modelos 3D de 22 mouses, em GLB, com a lista de peças de cada um.
- `third_party/image_sources/`: desenhos que deram origem às imagens.
- `ATTRIBUTION.json`: origem de cada identificador e mapeamento imagem/fonte.
- `CREDITS.md` e `LICENSES/upstream/`: créditos e textos de licença das fontes.

Dos 1.129 identificadores, 1.036 são reconhecidos pelo VID/PID da própria
marca, 54 por um canal HID do fabricante e 27 pelo nome exato do produto. Os
outros 12 são apenas para consulta.

## Como encontrar um modelo

Abra `profiles/` e procure pela marca e pelo modelo, ou aperte `T` na página do
repositório e digite o nome. O arquivo dentro da pasta mantém o identificador
usado pelo Harkness:

```text
profiles/
  Redragon M719RGB-PRO/
    README.md
    redragon-m719rgb-pro-56f9298256.json
```

Ao abrir a pasta, o GitHub mostra a imagem do modelo, a categoria, a conexão, os
identificadores USB e o crédito da imagem.

A barra de nomes como `M585/M590` vira hífen na pasta. Modelos com o mesmo nome
ficam na mesma pasta. O campo `pasta` do `index.json` indica onde está cada perfil.

## Conexão

O campo `conexoes` da ficha diz como o modelo se liga ao computador: `usb`, `p2`,
`sem_fio` (receptor de 2,4 GHz), `bluetooth` ou `interno` (teclado de notebook).
Mais de um valor indica um modelo híbrido. Sem o campo, a conexão não é conhecida.

| Conexão | Fichas |
| --- | ---: |
| USB | 656 |
| Híbrido: USB, sem fio e Bluetooth | 62 |
| Híbrido: USB e sem fio | 62 |
| Interno do notebook | 61 |
| Sem fio | 58 |
| Híbrido: USB e Bluetooth | 41 |
| Híbrido: sem fio e Bluetooth | 23 |
| Bluetooth | 15 |
| Híbrido: P2, sem fio e Bluetooth | 1 |
| Não informada | 1 |

A classificação vem das fontes, do nome do modelo e de uma lista revisada à mão.
Ela descreve o produto e não foi conferida em cada aparelho.

## Imagens

As imagens servem para reconhecer o modelo. São desenhos 2D, nunca fotos, e só entram
com licença que permite publicar, por isso 563 modelos ainda não têm imagem. Modelos da mesma
linha podem usar o mesmo desenho, como na fonte original. Os desenhos de teclado
mostram a disposição das teclas, não a cor do produto.

Os desenhos próprios do Harkness são brancos e cinza-claros, um para cada aparelho,
com a posição real dos botões e das teclas. Alguns trazem a logo da marca, só para
identificar o produto. Para sugerir um desenho, envie um SVG feito
por você, sem foto nem arte do fabricante, e informe o autor e a licença.

## Modelos 3D

`recursos.json` liga o identificador da ficha a dois arquivos de `models/`, com o SHA-256 de cada um:

- `glb`: o modelo, em metros, com botões, roda e zonas de luz em peças separadas.
- `pecas`: o nome de cada peça, o número do botão, o quanto ele afunda e a zona de luz.

São 22 mouses da ATK, Attack Shark, Corsair, Logitech, Razer, Redragon e VXE. O selo `aproximado` avisa que
a forma pode diferir do produto. Eles não foram conferidos em aparelhos reais. O campo `licenca` vale para cada modelo.

## Compatibilidade

O Harkness sempre compara o VID/PID e o tipo. O que falta para confirmar o
modelo depende da variante em `identificacao`:

- Com `nome`: exige também a conexão, a coleção HID (usage page e usage) e o
  nome de produto normalizado. Vale para chips vendidos a várias marcas.
- Sem `nome`, com `pagina` e `uso`: exige esse canal do fabricante, como o
  canal VIA dos teclados.
- Sem `nome` nem canal: o VID precisa ser da própria marca, segundo a lista do
  aplicativo. Nos demais VIDs o registro é só para consulta.

A seleção exige uma única correspondência. O campo `familia` indica o protocolo
do modelo, e o Harkness escolhe por ele o driver. Uma família que o aplicativo
ainda não conhece é aceita, e o dispositivo continua no HarknessU, o driver
genérico. `familia` nula indica que a fonte só traz o nome do produto.

Alguns modelos Logitech sem fio têm o número interno do receptor no lugar do
PID USB. O Windows mostra apenas o PID do receptor, então esses registros ainda
não são encontrados automaticamente. O campo `adaptador`
é apenas um identificador declarativo: este repositório não contém nem carrega
adaptadores ou drivers.

Os perfis descrevem capacidades como desconhecidas até confirmação no hardware.
A validação simulada verifica o formato e os seletores; não comprova
compatibilidade física com os dispositivos.

## Especificações

`especificacoes.json` guarda, por VID:PID, o que as fontes abertas e as páginas das marcas
informam sobre cada aparelho. `funcoes` diz o que o aparelho tem, não o que o Harkness controla. Cada valor traz a `fonte` e, quando existe, o `arquivo` de onde saiu. O endereço
completo é a `url` da fonte seguida do `arquivo`.

```json
"1038:1384": {
  "dpi": { "minimo": 50, "maximo": 6500, "passo": 50, "fonte": "libratbag", "arquivo": "data/devices/steelseries-rival.device" },
  "botoes": { "configuraveis": 6, "fonte": "libratbag", "arquivo": "data/devices/steelseries-rival.device" },
  "taxa_hz": { "valores": [125, 250, 500, 1000], "fonte": "libratbag", "arquivo": "src/driver-steelseries.c" }
}
```

| Dado | Mouses com o dado |
| --- | ---: |
| DPI | 248 |
| Botões | 147 |
| Taxa de resposta | 148 |
| Os três | 35 |

- `dpi`: faixa (`minimo`, `maximo`, `passo`) ou lista de `valores`. Só `maximo`
  indica que a fonte não informa o menor valor.
- `botoes`: `total` é o número de botões do produto. `configuraveis` é quantos a
  fonte permite configurar, sem contar o giro da roda nos modelos Corsair.
- `taxa_hz`: taxas que a fonte oferece. No libratbag e em parte do OpenRazer a lista
  vale para todos os modelos do mesmo protocolo, e o aparelho pode aceitar outras.

O que a fonte não informa, ou informa com mais de um valor, fica de fora. Não há dados para
Microsoft, HP, Apple, VXE, Lenovo, Dell e outras marcas menores. Os valores não foram
conferidos em cada aparelho e não autorizam o aplicativo a gravar nada.

O arquivo é separado das fichas porque o Harkness recusa uma ficha com campos que não
conhece. Assim, as versões já instaladas continuam funcionando.

## Zonas de luz

`iluminacao` diz quais luzes o aparelho tem em separado, para o aplicativo poder dar uma cor
a cada uma. `efeitos_luz` diz que efeitos as fontes oferecem em cada zona. Uma versão antiga do
Harkness ignora os dois campos.

```json
"25a7:fa7e": {
  "iluminacao": {
    "zonas": [{ "zona": "traseira" }, { "zona": "roda" }],
    "fonte": "openmouse", "arquivo": "dist/drivers/redragon/m719-pro-hid.js"
  },
  "efeitos_luz": {
    "zonas": { "traseira": ["fixo", "respiracao", "espectro"], "roda": ["fixo", "respiracao"] },
    "fonte": "openmouse", "arquivo": "dist/drivers/redragon/m719-pro-hid.js"
  }
}
```

| Tipo | Modelos com zonas de luz |
| --- | ---: |
| Teclados | 319 de 466 |
| Mouses | 165 de 394 |
| Headsets | 10 de 41 |
| Microfones | 5 de 34 |
| Controles | 5 de 40 |

Dos 504 modelos, 136 têm mais de uma zona e 319 têm a lista de efeitos.

- `zona`: identificador sem acento, como `logo`, `roda`, `teclas`, `faixa`, `traseira` ou `fones`.
- `leds`: quantos LEDs a zona tem, quando a fonte informa. `linhas` e `colunas` descrevem a matriz
  do teclado, que inclui posições sem LED.
- `cor`: `unica` quando a zona não muda de cor.
- `zonas_do_aparelho`: a fonte confirma o RGB, mas lê as zonas no próprio aparelho.

A falta do campo não quer dizer que o modelo não tenha luz: só que nenhuma das fontes a descreve.
As zonas não foram conferidas em cada aparelho e, como os outros dados, não autorizam o
aplicativo a gravar nada.

## Leituras

Uma variante pode ter `leituras`, que ensina o Harkness a ler um recurso. Hoje
só existe a bateria, e só no receptor do Redragon M719RGB-PRO (`25a7:fa7e`):

```json
"bateria": {
  "protocolo": "compx-receptor",
  "ligado": { "consulta": 3, "posicao": 0 },
  "consulta": 4,
  "nivel": { "posicao": 0, "mascara": 127, "fator": 10 },
  "carregando": [
    { "posicao": 0, "mascara": 128 },
    { "posicao": 1, "mascara": 255 }
  ]
}
```

- `ligado`: consulta que diz se o dispositivo está acordado. Zero é desligado.
- `nivel`: o byte da resposta, a máscara e o fator que resultam em 0 a 100%.
- `carregando`: qualquer valor diferente de zero indica carga.
- `posicao`: conta a partir do primeiro byte de dados da resposta.

A ficha não contém pacotes prontos nem comandos de gravação. O Harkness aceita
somente protocolos e consultas de uma lista fechada, monta cada pacote e recusa
a ficha inteira se algo estiver fora do formato. Inclua uma leitura apenas
depois de conferi-la no aparelho.

## Licenças e atribuição

As entradas e imagens derivadas mantêm as licenças das respectivas fontes.
Os avisos completos estão em `LICENSES/upstream/`; a atribuição por registro e
por imagem está em `ATTRIBUTION.json`. Os arquivos de origem das imagens também estão
incluídos. **Não há uma licença geral que substitua as licenças por origem.** Do material
original da Harkness, apenas os desenhos 2D e os modelos 3D têm licença própria (CC BY 4.0), que não cobre as logos. Consulte
[`CREDITS.md`](CREDITS.md) antes de reutilizar qualquer conteúdo.

## Privacidade

Os dados publicados são identificadores e descrições de modelos, seletores HID
e atribuições de fontes. Não incluem números de série, caminhos de dispositivos,
credenciais nem código-fonte do aplicativo. O aviso MIT de `libratbag` conserva
integralmente o contato público exigido pela licença.