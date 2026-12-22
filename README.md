# HarknessHIDLib

Catálogo declarativo de perfis HID para o Harkness. Este repositório contém
somente dados e documentação da biblioteca; não contém o código-fonte do
aplicativo.

## Conteúdo

- `index.json`: índice e hashes dos perfis (schema 2).
- `profiles/`: 950 perfis com 1.094 identificadores USB de 39 fabricantes.
- `images/`: 94 imagens PNG.
- `third_party/image_sources/`: SVGs correspondentes às imagens distribuídas.
- `ATTRIBUTION.json`: origem de cada identificador e mapeamento imagem/fonte.
- `CREDITS.md` e `LICENSES/upstream/`: créditos e textos de licença das fontes.

Dos 1.094 identificadores, 450 têm seletores de correspondência automática;
os outros 644 são apenas para consulta. Registros sem nome de produto não
participam da seleção automática.

## Compatibilidade

O Harkness compara VID/PID, tipo, conexão, coleção HID (usage page e usage) e
nome de produto normalizado. A seleção exige uma única correspondência exata;
um nome ausente ou divergente não é tratado como curinga. O campo `adaptador`
é apenas um identificador declarativo: este repositório não contém nem carrega
adaptadores ou drivers.

Os perfis descrevem capacidades como desconhecidas até confirmação no hardware.
A validação simulada verifica o formato e os seletores; não comprova
compatibilidade física com os dispositivos.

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