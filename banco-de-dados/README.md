# Banco de exercícios PNP

Catálogo de 268 demonstrações da pasta Exercícios do Vimeo. Os vídeos são reproduzidos por iframe em `player.vimeo.com`; não são arquivos locais nem links que redirecionam para a página do Vimeo.

## Publicação

Copiar somente `index.html`, `v.html`, `videos.js` e `logo-pnp.png` para a pasta `banco-de-dados` do site `personalnapratica`. A página principal fica em `/banco-de-dados/`. Cada exercício tem um endereço `v.html?e=` seguido de um código aleatório de 128 bits. Funciona em hospedagem estática, inclusive GitHub Pages, sem alterar configuração nem rotas existentes.

Os links não são sequenciais e não dependem do nome do exercício. Isso dificulta adivinhação, mas não substitui autenticação: o catálogo exibe os links, e quem recebe um link pode compartilhá-lo. As páginas pedem aos buscadores para não indexá-las.

## Manutenção

`inventario-vimeo.json` guarda os identificadores e títulos originais obtidos da interface do Vimeo. `catalogo.json` preserva os códigos permanentes de cada vídeo. Não apagar esse arquivo nem regenerar os códigos, para não quebrar fichas de treino já compartilhadas.

Executar `node preparar-banco.cjs` depois de revisar o inventário. As categorias são uma organização inicial por tipo de força e podem ser ajustadas editorialmente. Nomes iguais em vídeos diferentes são mantidos; a identificação é pelo ID único do Vimeo.

O player solicita picture-in-picture após interação do usuário quando o navegador permite e mantém reprodução na página quando esse modo não é aceito. Restrições de incorporação configuradas no Vimeo continuam valendo.
