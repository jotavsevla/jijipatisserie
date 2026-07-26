# JIJI Confeitaria Artesanal

Landing page responsiva para uma confeitaria artesanal de Montes Claros. O site apresenta marca, destaques e galeria de produtos e transforma cada item em um contato contextual pelo WhatsApp.

## Estado

Website estático pronto para demonstração. Não há backend, checkout, estoque ou persistência: catálogo, textos, imagens e contatos são configurados no próprio repositório.

## Funcionalidades

- catálogo orientado por dados em `assets/js/data.js`;
- galeria filtrável e ordenação por categoria/destaque/título;
- slider com autoplay e suporte a `prefers-reduced-motion`;
- links de WhatsApp com mensagem específica por produto;
- imagens lazy-loaded com fallback em caso de erro;
- navegação responsiva e recursos de acessibilidade;
- SEO básico, Open Graph e dados estruturados `LocalBusiness`.

## Arquitetura

```text
index.html
├── assets/css/styles.css  → layout e sistema visual
├── assets/js/data.js      → conteúdo e configuração comercial
└── assets/js/main.js      → renderização, filtros, slider e interações
```

O projeto não possui etapa de build. Os módulos JavaScript exigem que a página seja servida por HTTP; abrir o HTML diretamente pode ser bloqueado pelo navegador.

## Executar localmente

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000`.

## Decisões técnicas

- DOM criado com `createElement` e `textContent`, reduzindo risco de injeção ao editar o catálogo.
- Ordenação cria uma cópia do array e usa `localeCompare("pt-BR")`, preservando a fonte de dados.
- Event listeners, `IntersectionObserver` e timers são adequados ao ciclo de vida de uma página única; se o código migrar para navegação SPA, será necessário desmontá-los explicitamente para evitar retenção de referências.
- O custo de renderização e ordenação é pequeno para o catálogo atual. Para centenas de itens, paginação/virtualização e imagens responsivas tornam-se importantes.

## Manutenção do catálogo

1. otimize imagens para WebP/AVIF e defina texto alternativo descritivo;
2. adicione ou edite o item em `assets/js/data.js`;
3. confirme preço, categoria, texto do WhatsApp e direitos de uso da imagem;
4. teste teclado, mobile, redução de movimento e links externos;
5. atualize os dados estruturados quando endereço ou redes sociais mudarem.

## Limitações e próximos passos

- remover o arquivo histórico `index.html.backup` e imagens legadas não referenciadas após confirmação;
- automatizar checagem de links, HTML e acessibilidade;
- gerar tamanhos responsivos (`srcset`) para reduzir transferência;
- definir política de privacidade/cookies caso analytics seja incluído;
- usar um CMS ou painel somente se a equipe realmente precisar editar o catálogo sem Git.

## Portfólio

Projeto complementar de frontend do perfil [jotavsevla](https://github.com/jotavsevla). O foco principal do portfólio permanece backend e engenharia de plataforma.
