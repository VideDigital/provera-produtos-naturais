# PROVERA PRODUTOS NATURAIS

Vitrine demonstrativa da **Provera Produtos Naturais**, construída em HTML, CSS e JavaScript puro para publicação no GitHub Pages.

## O que já funciona

- Layout responsivo (desktop e celular).
- Catálogo com 6 produtos de referência observados no perfil @proveraprodutosnaturais.
- Pesquisa e filtros por categoria.
- Seleção de itens e montagem de uma mensagem para consultar preços e estoque.
- Seções institucionais, dúvidas frequentes, navegação e contatos.
- Eventos preparados no `dataLayer` para integração futura ao Google Tag Manager.

**Não é um e-commerce**: não coleta pagamento, não possui checkout, estoque ou backend.

## Publicar no GitHub Pages

No GitHub, acesse **Settings → Pages → Build and deployment**, escolha **Deploy from a branch**, selecione `main` e `/(root)` e salve.

Depois de ativar, a URL esperada será:
https://videdigital.github.io/provera-produtos-naturais/

O GitHub Pages pode exigir alguns instantes para implantar a primeira versão. A publicação não foi confirmada automaticamente neste repositório.

## Ajustes obrigatórios antes de divulgar

1. Confirmar com o responsável o WhatsApp comercial, endereço, horários e opções de entrega. Como o número **não foi confirmado**, o protótipo direciona ao Instagram.
2. Confirmar os produtos exatos, marcas, versões e estoque. A vitrine mostra apenas exemplos identificados nas publicações.
3. Substituir as fotos temporárias de produtos (URLs externas de marcas/comércios) por imagens oficiais autorizadas, hospedadas no repositório.
4. Aprovar logo, identidade visual e conteúdo institucional.
5. Validar política de privacidade/termos e requisitos comerciais se houver coleta de dados, checkout ou tracking.
6. Remover `<meta name="robots" content="noindex, nofollow">` apenas quando houver autorização para indexação em buscadores.

## Configurar o WhatsApp

No final de `index.html`, localize `const CONFIG` e informe um número **confirmado** com DDI e DDD, usando apenas dígitos, por exemplo:

```js
whatsappPhone: "5511999999999"
```

Sem esse número, o site abre o Instagram, e a seleção poderá ser copiada para o Direct.

## Arquivos

- `index.html`: HTML, CSS e JavaScript do site.
- `README.md`: instruções e pendências.

**Agência VIDE · primeira versão demonstrativa.**
