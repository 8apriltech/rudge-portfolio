# rudge-portfolio

Portfólio pessoal de Rudge Santana, em português e inglês: https://rudge.8april.com.br

Site estático, sem etapa de build.

- `site/index.html`: página inteira (HTML, CSS e JavaScript)
- `site/img/`: telas dos sistemas e imagem da agente MarIAh
- `site/og.png`: imagem de prévia ao compartilhar o link
- `docker-compose.yml`: nginx atrás do Traefik, no VPS

## Editar

A trajetória fica na lista `jobs` e os sistemas na lista `work`, no fim do `index.html`.
Os textos são escritos em português. Cada um tem sua tradução na lista `en`, cuja chave é o texto em português exato: ao mudar um texto, mude também a chave e a tradução.

Para ver localmente, abra `site/index.html` no navegador. Com `#en` no final do endereço, a página abre em inglês.

## Publicar

Um push em `main` que altere `site/` copia os arquivos para `/opt/rudge-portfolio-site` no VPS.
O deploy precisa dos secrets `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY` e `VPS_KNOWN_HOSTS` neste repositório. Sem eles, é ignorado com um aviso. Arquivos removidos do repositório não são apagados do servidor.
