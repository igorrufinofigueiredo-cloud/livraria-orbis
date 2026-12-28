# Livraria Orbis

Site estático publicado em orbis.igassessoria.com.br.

O `index.html` só aceita `css/estilo.css` e `js/app.js` com a impressão digital (atributo `integrity`) igual à do arquivo. Mudou um dos dois: gerar o novo SHA-384, trocar o `integrity` e subir o número do `?v=`. Sem isso o navegador recusa o arquivo.
