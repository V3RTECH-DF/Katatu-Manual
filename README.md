# Manual do Katatu

Fonte do manual do usuário do Katatu. Publicado em https://docs.katatu.com.br pelo serviço de manuais
do truenas-v3rtech (motor Starlight), que lê este repositório a cada 2 minutos.

- `conteudo/`: páginas em Markdown (o caminho do arquivo é o endereço).
- `produto.config.json`: identidade, papéis, temas e busca.
- `publico/`: arquivos servidos como estão (logo e capturas de tela em `assets/`).
- `urls-antigas.txt`, `testes/busca.json`: apoio aos testes do modelo (todo endereço do site anterior continua respondendo).

Publicar: commit no `main`, `git push` e `tools/manuais.sh publicar katatu` (repositório `v3rtech-scripts`).
Detalhes: `v3rtech-infra/docs/v3rtech-manuais.md`. Não há mais GitHub Pages.

## O app usa esta mesma fonte

O app do Katatu mostra o manual dentro de si a partir de `conteudo/` e das imagens de `publico/assets/`
(Katatu-Code#259, desde a 1.6.2): a publicação do app (`Projeto/bin/publicar-katatu.sh`) leva as duas pastas
para dentro da imagem. Texto novo entra só aqui; não há mais cópia no formato antigo.
