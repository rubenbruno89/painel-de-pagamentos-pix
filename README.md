# 💸 Painel de Pagamentos Pix

Aplicação web para organizar pagamentos de colaboradores via Pix, gerando QR Codes em massa a partir de uma planilha.

## 🔗 Acesso
**https://rubenbruno89.github.io/painel-de-pagamentos-pix**

## ✨ Funcionalidades
- Modelo de planilha Excel para download
- Importação de XLSX, XLS e CSV, com validação de CPF, chave Pix e valor
- Recusa de linhas duplicadas
- QR Code e código "Pix copia e cola" por colaborador
- Download dos QR Codes (individual em PNG ou pendentes em ZIP)
- Marcação de pago com data e hora, busca, filtros e histórico
- Indicadores de totais e relatório em Excel

## 🚀 Como usar
1. Baixe o modelo Excel e preencha: Nome completo, CPF, Chave PIX, Valor e Descrição (apague a linha de exemplo).
2. Informe a cidade e importe a planilha.
3. Leia cada QR Code no app do seu banco e confira recebedor e valor.
4. Marque como **PAGO** (clique duas vezes para confirmar).

> Chave do tipo telefone deve começar com `+55`.

## ⚠️ Limitações e segurança
- A confirmação é **manual**: o sistema não consulta o banco nem faz transferências.
- Os QR Codes são **estáticos** e podem ser pagos mais de uma vez.
- Os dados ficam no `localStorage` do navegador, sem criptografia ou login. Evite computadores compartilhados.
- **Nunca envie planilhas ou relatórios com dados reais para o repositório.**

## 🛠️ Tecnologias
HTML, CSS e JavaScript, com [SheetJS](https://sheetjs.com), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) e [JSZip](https://stuk.github.io/jszip/).

## 📦 Publicação (GitHub Pages)
1. Envie `index.html` e `README.md` para a raiz do repositório `painel-de-pagamentos-pix`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
