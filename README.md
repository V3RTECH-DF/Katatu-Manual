# Manual do Katatu

Fonte do manual do usuário do Katatu. Publicado em https://docs.katatu.com.br pelo serviço de manuais
do truenas-v3rtech (motor Starlight), que lê este repositório a cada 2 minutos.

- `conteudo/`: páginas em Markdown (o caminho do arquivo é o endereço).
- `produto.config.json`: identidade, papéis, temas e busca.
- `publico/`: arquivos servidos como estão (logo e capturas de tela em `assets/`).
- `urls-antigas.txt`, `testes/busca.json`: apoio aos testes do modelo (todo endereço do site anterior continua respondendo).

Publicar: commit no `main`, `git push` e `tools/manuais.sh publicar katatu` (repositório `v3rtech-scripts`).
Detalhes: `v3rtech-infra/docs/v3rtech-manuais.md`. Não há mais GitHub Pages.

## Pastas `docs/` e `assets/` (cópia legada, temporária)

O app do Katatu (Katatu-Code: `Dockerfile`, `Projeto/bin/publicar-katatu.sh` e o leitor do manual dentro do app)
ainda lê os capítulos de `docs/` e as imagens de `assets/`, com o formato antigo (frontmatter `permalink`/`nav_order`).
Estas pastas são a **cópia congelada** de antes da migração para o Starlight (741c923) e **não alimentam o site**.
A fonte do site é `conteudo/` e `publico/`. Enquanto o app não passar a ler `conteudo/` e `publico/assets/`,
mudanças de texto precisam ir nas duas, ou o app adaptar-se e estas pastas serem removidas.
