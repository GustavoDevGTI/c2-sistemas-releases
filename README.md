# C² - Sistemas — instaladores

Este repositório publica os instaladores oficiais dos programas C² - Sistemas para Windows x64.
O código-fonte fica em um repositório privado.

## Baixar o C² - Central (launcher)

**[c2-central-windows-x64.msi](https://github.com/GustavoDevGTI/c2-sistemas-releases/releases/latest/download/c2-central-windows-x64.msi)**: sempre a última versão.

Instale o Central e use-o para instalar e atualizar os demais programas (C² - CAD e outros).
O Central confere a assinatura do catálogo e o SHA-256 de cada instalador antes de executar.

## Releases

- `<programa>-v<versão>` (por exemplo `c2-cad-v0.10.1`): o MSI daquela versão e o
  `SHA256SUMS.txt`.
- **Canal** (release marcada como *latest*): `c2-catalogo.json`, a assinatura
  `c2-catalogo.json.sig` e a cópia do launcher com nome fixo.

Os instaladores são prévias de desenvolvimento sem assinatura digital de código; o Windows pode
exibir um aviso do SmartScreen ao abrir um MSI baixado pelo navegador.

Site: https://www.c2sistemas.com/