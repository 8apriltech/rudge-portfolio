# rudge-portfolio

Portfólio pessoal de Rudge Santana, em português e inglês: https://rudge.8april.com.br

Site estático, sem etapa de build.

- `site/index.html`: página inteira (HTML, CSS e JavaScript)
- `site/img/`: telas dos sistemas e imagem da agente MarIAh
- `site/cv/`: currículos em PDF; o botão entrega o do idioma da página
- `site/og-rudge.jpg`: imagem de prévia ao compartilhar o link
- `docker-compose.yml`: nginx atrás do Traefik e sincronização com o GitHub, no VPS

## Editar

A trajetória fica na lista `jobs` e os sistemas na lista `work`, no fim do `index.html`.
Os textos são escritos em português. Cada um tem sua tradução na lista `en`, cuja chave é o texto em português exato: ao mudar um texto, mude também a chave e a tradução.

Para ver localmente, abra `site/index.html` no navegador. Com `#en` no final do endereço, a página abre em inglês.

## Publicar

Basta enviar para a `main`. No VPS, o contêiner `rudge-portfolio-sync` busca este repositório a cada 2 minutos, e o nginx serve a pasta `site/` dessa cópia. Não é preciso nenhuma credencial. O GitHub Actions confere se a página no ar ficou igual à do repositório.

- Não reescreva o histórico da `main` (force push): a sincronização só aceita avanços.
- O `docker-compose.yml` não se atualiza sozinho: se ele mudar, atualize o projeto `rudge-portfolio` no Docker Manager da Hostinger.
