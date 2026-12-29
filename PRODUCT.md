# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Pessoas que querem comer ou beber na Zona Norte de São Paulo, em dois momentos com o mesmo peso (confirmado pelo dono em 29/12/2026):
- **Decidir na hora:** no celular, muitas vezes já na rua ou combinando com o grupo. Quer escolher rápido e sair.
- **Planejar antes:** compara lugares com calma, guarda opções e combina para outro dia.

## Product Purpose
Ajudar a pessoa a sair de "pra onde a gente vai?" para um lugar escolhido, com o caminho aberto no Maps. Funciona quando ela encontra uma opção que combina com o rolê sem precisar garimpar avaliações.

## Positioning
Uma seleção só da Zona Norte, organizada pela ocasião (com quem e para quê), e não por categoria de cozinha. Cada lugar traz o que pedir, se está aberto agora e quem indicou.

## Operating Context
Página única em português, aberta por link no celular ou no computador. Sai dela para o Google Maps ("Chegar") e para o Instagram do lugar.

## Capabilities and Constraints
- 272 lugares com nota (quando há fonte confiável), número de avaliações, faixa de preço, horário por dia, descrição curta, o que pedir, bairro, região e coordenadas.
- Entradas: ocasião, vontade (tipo de comida), abertos agora, busca, mapa, lista pessoal e sorteio.
- Filtros por região e por aberto agora; ordem por distância de um metrô, de um bairro ou da própria pessoa.
- Lista "Quero ir" guardada só no navegador, na chave `zn-fav`. Listas já salvas precisam continuar funcionando.
- Arquivo estático `index.html`, sem etapa de build. O mesmo arquivo serve o GitHub Pages (mapa OpenStreetMap e localização) e um artifact do Claude (mapa vetorial próprio, sem localização; imagens só como arquivos próprios).
- Notas, preços e horários são do Google Maps, consultados em 22/12/2026, e mudam.

## Brand Commitments
- Nome "Pra onde hoje, ZN?" e o tom informal: "Tá com vontade de quê?", "Quero ir", "Escolhe pra mim".
- Escolha por ocasião como entrada principal: date, boteco com a turma, café da manhã, com a família, música ao vivo.
- Sorteio entre os lugares abertos.
- Pedido do dono para o redesenho: mais realista e menos caricato, layout mais limpo, ícones e ilustrações refinados, formato moderno, com boas práticas de UX e interface. O visual anterior é referência do que evitar ("cara de guia dos anos 90").

## Evidence on Hand
- Dados dos 272 lugares e links das indicações dentro de `index.html`.
- Não há foto de nenhum dos lugares. O dono aprovou fotos livres (Unsplash) por tipo de comida ou ocasião, com aviso de que são ilustrativas. Nunca apresentar uma foto como sendo da casa.
- "Quem indica" e os selos Consagrado, Achado e Indicado são dados reais. O formato deles pode mudar.

## Product Principles
1. A escolha rápida e a comparação têm o mesmo peso.
2. Começar pela ocasião, não pela categoria.
3. Mostrar cedo o que decide: aberto agora, onde fica, quanto custa, o que pedir.
4. Nunca sugerir uma informação que não existe, inclusive em imagens.

## Accessibility & Inclusion
Português do Brasil. Uso com uma mão no celular, tema claro e escuro, teclado e leitor de tela. Nenhum padrão formal foi definido.
