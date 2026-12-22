# HarknessHIDLib

Catálogo declarativo de perfis HID para o Harkness. Este repositório contém
somente dados e documentação da biblioteca; não contém o código-fonte do
aplicativo.

## Conteúdo

- `index.json`: índice e hashes dos perfis (schema 2).
- `profiles/`: 950 perfis com 1.094 identificadores USB de 39 fabricantes, em
  uma pasta com o nome de cada modelo.
- `images/`: 94 imagens PNG.
- `third_party/image_sources/`: SVGs correspondentes às imagens distribuídas.
- `ATTRIBUTION.json`: origem de cada identificador e mapeamento imagem/fonte.
- `CREDITS.md` e `LICENSES/upstream/`: créditos e textos de licença das fontes.

Dos 1.094 identificadores, 1.003 são reconhecidos pelo VID/PID da própria
marca, 54 por um canal HID do fabricante e 28 pelo nome exato do produto. Os
outros 9 são apenas para consulta.

## Como encontrar um modelo

Abra `profiles/` e procure pela marca e pelo modelo, ou aperte `T` na página do
repositório e digite o nome. O arquivo dentro da pasta mantém o identificador
usado pelo Harkness:

```text
profiles/
  Redragon M719RGB-PRO/
    redragon-m719rgb-pro-56f9298256.json
```

A barra de nomes como `M585/M590` vira hífen na pasta. Modelos com o mesmo nome
ficam na mesma pasta. O campo `pasta` do `index.json` indica onde está cada perfil.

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
por imagem está em `ATTRIBUTION.json`. Os SVGs-fonte das imagens também estão
incluídos. **Não há uma licença geral que substitua as licenças por origem nem
uma licença adicional para o material original da Harkness.** Consulte
[`CREDITS.md`](CREDITS.md) antes de reutilizar qualquer conteúdo.

## Privacidade

Os dados publicados são identificadores e descrições de modelos, seletores HID
e atribuições de fontes. Não incluem números de série, caminhos de dispositivos,
credenciais nem código-fonte do aplicativo. O aviso MIT de `libratbag` conserva
integralmente o contato público exigido pela licença.