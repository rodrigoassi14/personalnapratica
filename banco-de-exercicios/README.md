# Banco de exercícios PNP

Catálogo de 1.496 demonstrações da pasta Banco de Exercícios do Vimeo: 268 vídeos anteriores e 1.228 novos. Os vídeos são reproduzidos por iframe em `player.vimeo.com`, incluindo o código `h` dos vídeos não listados. As categorias são Aquecimento, Estabilização, Tensional, Explosiva e Rápida.

## Publicação

Copiar somente `index.html`, `v.html`, `videos.js` e `logo-pnp.png` para a pasta `banco-de-exercicios` do site `personalnapratica`. A página principal fica em `/banco-de-exercicios/` (antes era `/banco-de-dados/`; links já enviados com o endereço antigo deixam de abrir se a pasta antiga for apagada). Cada exercício tem um endereço `v.html?e=` seguido de um código aleatório de 128 bits. Funciona em hospedagem estática, inclusive GitHub Pages, sem alterar configuração nem rotas existentes.

Os links não são sequenciais e não dependem do nome do exercício. Isso dificulta adivinhação, mas não substitui autenticação: o catálogo exibe os links, e quem recebe um link pode compartilhá-lo. As páginas pedem aos buscadores para não indexá-las.

## Manutenção

`inventario-vimeo.json` guarda os identificadores e títulos originais obtidos da interface do Vimeo. `catalogo.json` preserva os códigos permanentes de cada vídeo. Não apagar esse arquivo nem regenerar os códigos, para não quebrar fichas de treino já compartilhadas.

Executar `node preparar-banco.cjs` depois de revisar o inventário. O lote novo usa as categorias das pastas de origem e a correspondência exata entre nome do arquivo e título no Vimeo. Os 51 repetidos excluídos da auditoria não entram no catálogo. Nomes iguais em vídeos diferentes são mantidos; a identificação é pelo ID único do Vimeo.

`lote-vimeo-2026-12-10/inventario-vimeo-novos.json` guarda os endereços e títulos coletados na interface do Vimeo. `manifesto-envio.json` registra categoria de origem, ID, código de incorporação e slug de cada vídeo novo. O gerador preserva todos os registros antigos e reutiliza os slugs dos novos nas próximas execuções. `node preparar-publicacao.cjs` valida os arquivos e sincroniza as cópias locais da pasta `banco-de-exercicios`.

O vídeo não toca sozinho: um toque no vídeo toca com som e outro toque pausa. Quando o vídeo acaba ele para; para ver de novo é só dar o play. O toque no vídeo não manda para a janela flutuante (picture-in-picture): para isso existe o ícone no canto de baixo, à direita. Se o navegador pedir, a página mostra "Agora toque no vídeo para abrir a janela flutuante". O ícone só aparece nos navegadores que têm janela flutuante. Restrições de incorporação configuradas no Vimeo continuam valendo.
