# Mercado Solidário

Caixa de mercado solidário que transforma a câmera do celular em leitor de código de barras.
As compras são pagas com o dinheiro solidário que a igreja entrega.

## Como usar

1. **Caixa:** digite o nome de quem está comprando e, se quiser, quanto dinheiro solidário a pessoa recebeu. Toque em **Começar compra**.
2. Toque em **Abrir câmera** e aponte para o código de barras: o produto entra no carrinho com um bipe.
3. Toque em **Pagar**. Com saldo informado, o valor é descontado do saldo; sem saldo, digite o valor entregue e o app calcula o troco.
4. Sai um cupom com o nome da pessoa, e a compra vai para o **Histórico**.

## Tabela de preços

- A tela **Tabela de preços** cadastra, edita e exclui produtos.
- Para cadastrar, leia o código (botão **Foto**) ou digite, depois informe o nome e o preço.
- Produto sem código de barras: deixe o código em branco. O app cria um código interno (começa com 2) e você imprime a etiqueta em **Imprimir etiquetas**.
- A tabela padrão fica no início do script do `index.html` (`PADRAO`). Mudanças feitas na tela ficam guardadas só no aparelho.

## Histórico

Guarda as compras finalizadas (nome, data, itens e total) no próprio aparelho. Dá para copiar tudo e colar numa planilha.

## Leitura do código

- Usa o `BarcodeDetector` nativo quando o navegador tem (Chrome no Android).
- Nos outros (Safari no iPhone, por exemplo) usa a biblioteca [ZXing](https://github.com/zxing-js/library), carregada do unpkg.
- A câmera ao vivo só funciona em páginas com **https** (o GitHub Pages já é). Se a câmera estiver bloqueada, use **Tirar foto do código**.

## Rodar no computador

```
python -m http.server 8765
```

Depois abra http://localhost:8765.
