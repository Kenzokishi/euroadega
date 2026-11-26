# EuroAdega — loja online de bebidas

Site de uma adega de Porto Velho: o cliente monta o pedido no carrinho e fecha pelo WhatsApp. O dono controla estoque, vendas, promoções e finanças num painel dentro do próprio site.

**[Abrir a demo](https://kenzokishi.github.io/euroadega/)** · para testar o painel, clique em **Painel** no canto da tela ou abra o endereço com `#admin`.

<img src="docs/desktop.jpg" alt="Primeira dobra da loja com a garrafa em destaque e a chamada Sua bebida tá aqui" width="100%">

<p align="center"><img src="docs/mobile.jpg" alt="A loja no celular" width="300"></p>

## O que tem

- **Confirmação de idade** antes de entrar, porque a loja vende bebida alcoólica.
- **Vitrine que mostra só o que tem em estoque**, com destaques por categoria, promoções e status de aberto ou fechado pelo horário.
- **Carrinho** que monta a mensagem do pedido e abre o WhatsApp da loja.
- **Painel do dono:** cadastro de produtos e estoque, registro de vendas no balcão, promoções e resumo financeiro. Ao publicar, o cliente vê a loja atualizada na hora.

## Como foi feito

Página única, com HTML, CSS e JavaScript, e as imagens embutidas no próprio arquivo. Na demo, o painel salva produtos, vendas e configurações no próprio navegador (`localStorage`), e o botão **Publicar** atualiza a vitrine com o que está no painel.

> Projeto real de cliente. Nesta versão, o telefone, a chave Pix e os produtos são fictícios.
