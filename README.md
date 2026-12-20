# Srta. Bikini — Moda Praia

Site estático da loja Srta. Bikini (Olinda/PE): HTML5, CSS e JavaScript puro, sem framework e sem backend.

## Como rodar
Abra o `index.html` no navegador ou sirva a pasta com qualquer hospedagem estática.

## Estrutura
- `index.html` — página completa (estilos e scripts embutidos)
- `assets/` — imagens do site

O pedido é montado no navegador e enviado pelo WhatsApp da loja.

## Catálogo editável (Google Sheets)
Os produtos da vitrine vêm da planilha **Srta. Bikini — Produtos**:
https://docs.google.com/spreadsheets/d/1Fjbnu87YrNCtu92KkVHL38NiRm6UE1-MrcFdKdr5Zjs/edit

Para atualizar, edite a planilha (colunas: `id`, `nome`, `categoria`, `preco`, `tamanhos`, `cores`, `imagem`, `ativo`, `link_instagram`):
- `preco` no formato `149,90`; `tamanhos` e `cores` separados por `;`
- `categoria`: `biquinis`, `maios`, `saidas` ou `acessorios`
- `ativo`: `sim` mostra na vitrine, `não` esconde
- A planilha precisa estar compartilhada como “qualquer pessoa com o link pode ver” para o site conseguir ler. Se a leitura falhar, o site usa os produtos embutidos no `index.html` como reserva.

## Imagens
As 7 fotos atuais estão otimizadas em WebP dentro de `images.js` (cerca de 490 KB no total), para o site funcionar direto do repositório, sem precisar enviar a pasta `assets/`. Na planilha, a coluna `imagem` pode continuar com os nomes atuais (`assets/hero.jpg`, `assets/maio.jpg` etc.) ou receber o link público de uma foto nova.
