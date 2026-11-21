# Finalizados

Site estático (GitHub Pages, deploy automático no push da `main`) com os jogos finalizados da família. Sem build: dados em `data/profiles.json`, render em `js/app.js` (agrupa por `plataforma`, ordena por data).

## Incluir jogo
- Entrada no perfil em `profiles.json`: `nome`, `plataforma`, `imagem`, `data_finalizacao` (AAAA-MM-DD), `avaliacao`, `prints`.
- Plataforma escrita como "Playstation 5", "Nintendo Switch 2" (vira o título da seção).
- Imagens em `images/games/<slug>/` (slug minúsculo com hífens): `cover.jpg` + `print-01.jpg`...
- Capa: oficial do IGDB (`images.igdb.com/igdb/image/upload/t_cover_big_2x/<id>.jpg`, id pela página do jogo no igdb.com), recortada ao centro para 2:3 e salva 452x678. Wikipédia só tem capa ~250 px.
- Prints do PS5 vêm em 4K (`E:\PS5\CREATE\Screenshots\<jogo>`): reduzir para 1920x1080, JPEG q85.

## Rodar local
`python -m http.server 8765 --directory .` e abrir http://localhost:8765
