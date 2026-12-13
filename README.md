# Caixa do mercado

Simulador de caixa de supermercado que transforma a câmera do celular em leitor de código de barras.

## Como usar

1. Abra o site no celular e toque em **Abrir câmera** (permita o acesso à câmera).
2. Aponte para o código de barras: o produto entra no carrinho com um bipe.
3. Toque em **Pagar** e escolha dinheiro, Pix, débito ou crédito. No fim sai um cupom (simulação, sem valor fiscal).

Para testar sem produtos em mãos, abra o site no computador e aponte o celular para os
**Códigos para testar** no fim da página. Produtos reais também funcionam: se o código não estiver
cadastrado, o caixa pede nome e preço e guarda no próprio aparelho.

## Leitura do código

- Usa o `BarcodeDetector` nativo quando o navegador tem (Chrome no Android).
- Nos outros (Safari no iPhone, por exemplo) usa a biblioteca [ZXing](https://github.com/zxing-js/library), carregada do unpkg.
- Formatos: EAN-13, EAN-8, UPC-A, UPC-E, Code 128, Code 39, ITF e QR Code.

A câmera ao vivo só funciona em páginas com **https** (ou em `localhost`). O GitHub Pages já serve com https.
Se a câmera estiver bloqueada, o botão **Tirar foto do código** abre a câmera do celular e lê o código pela foto.

## Publicar no GitHub Pages

```
gh repo create caixa-do-mercado --public --source . --push
gh api -X POST repos/{owner}/caixa-do-mercado/pages -f "source[branch]=main" -f "source[path]=/"
```

O site fica em `https://<seu-usuario>.github.io/caixa-do-mercado/` depois de um ou dois minutos.

## Rodar no computador

```
python -m http.server 8765
```

Depois abra http://localhost:8765.

Produtos, códigos e preços da lista de teste são fictícios.
