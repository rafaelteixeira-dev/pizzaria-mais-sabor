# Pizzaria + Sabor — Modelo Comercial de Pedidos Online

Site demonstrativo profissional para pizzarias, criado em **HTML, CSS e JavaScript puro**, com foco em apresentação comercial, performance mobile e pedidos pelo WhatsApp.

## Proposta comercial

Um modelo pronto para transformar o cardápio da pizzaria em uma experiência digital simples, bonita e funcional, permitindo que o cliente monte o pedido e envie tudo formatado direto pelo WhatsApp.

## Recursos principais

- Home comercial com identidade visual de pizzaria
- Combos promocionais
- Cardápio com sabores salgados e doces
- Categoria e preço em cada sabor
- Preços por categoria
- Montagem de pizza com 1 ou 2 sabores
- Borda recheada opcional
- Carrinho de pedidos
- Formulário do cliente antes do WhatsApp
- Campos de endereço ocultados automaticamente em retirada
- Envio do pedido formatado para WhatsApp
- Toasts visuais no lugar de `alert()`
- Layout responsivo para desktop e mobile
- Botão fixo mobile para montar pizza
- Imagens otimizadas em WebP
- Seção de localização com Google Maps
- ZIP limpo sem pasta `.git`

## Estrutura

```text
index.html
style.css
script.js
README.txt
assets/
```

## Personalização

Cardápio, preços, imagens, telefone, endereço, cores, combos e funcionalidades podem ser personalizados para qualquer pizzaria.

## Publicação no GitHub Pages

Envie `index.html`, `style.css`, `script.js`, `README.txt` e a pasta `assets/` diretamente na raiz do repositório.


Correção mobile: o botão fixo 'Montar minha pizza' agora desaparece enquanto o modal de montagem está aberto, evitando cobrir o botão 'Adicionar ao pedido'.


## Revisão pré-GitHub

Checklist executado antes da entrega:

- Sem marcadores de conflito Git
- Sem pasta `.git` no ZIP
- Sem referência quebrada em `assets/`
- Carrinho não sobe antes dos produtos no mobile
- Botão fixo mobile não cobre o modal
- Modal limpa scroll ao fechar
- Taxa de entrega informada como confirmação pelo WhatsApp
- Formulário do cliente validado antes do envio
- Campos de endereço ocultos para retirada
- Toast visual no lugar de alerta nativo
- Imagens otimizadas — assets com aproximadamente 0.89 MB

