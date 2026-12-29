---
name: Pra onde hoje, ZN?
description: Guia que abre já com um lugar para ir, em verde-garrafa e fotos de comida
colors:
  garrafa: "#123d30"
  garrafa-claro: "#1f5644"
  etiqueta: "#f6bb42"
  etiqueta-tinta: "#2a1c00"
  papel: "#ffffff"
  tinta: "#14211c"
  tinta-suave: "#54635c"
  vidro: "#eef3f0"
  vidro-forte: "#e1eae5"
  linha: "#dde5e0"
  coracao: "#d23f2b"
  estrela: "#c98a06"
  foco: "#1666c4"
typography:
  display:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "3.25rem"
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "1.625rem"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
rounded:
  etiqueta: "8px"
  foto: "14px"
  bloco: "16px"
  painel: "20px"
  pilula: "22px"
spacing:
  xs: "8px"
  sm: "14px"
  md: "20px"
  lg: "28px"
  xl: "52px"
components:
  botao-principal:
    backgroundColor: "{colors.garrafa}"
    textColor: "{colors.papel}"
    typography: "{typography.label}"
    rounded: "{rounded.pilula}"
    height: "44px"
    padding: "0 18px"
  botao-suave:
    backgroundColor: "{colors.vidro}"
    textColor: "{colors.tinta}"
    typography: "{typography.label}"
    rounded: "{rounded.pilula}"
    height: "44px"
    padding: "0 18px"
  etiqueta-aberto:
    backgroundColor: "{colors.etiqueta}"
    textColor: "{colors.etiqueta-tinta}"
    rounded: "{rounded.etiqueta}"
    padding: "4px 10px"
  busca:
    backgroundColor: "{colors.vidro}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.pilula}"
    height: "44px"
---

# Design System: Pra onde hoje, ZN?

## Overview
**Creative North Star: "A vitrine acesa"**

O guia funciona como a vitrine de uma casa aberta à noite: painel verde-garrafa, comida iluminada e uma etiqueta que diz até que horas dá para entrar. A página abre com uma resposta, não com um formulário.

A cor saturada vem das fotos. A interface fica em branco, verde-garrafa e um cinza-esverdeado bem claro, e o âmbar aparece quase só na etiqueta de aberto. A tela serve igualmente a quem decide na rua, pelo celular, e a quem compara com calma, com lista e mapa lado a lado.

**Key Characteristics:**
- Fotografia real de comida no lugar de ilustração.
- Uma família tipográfica, a Onest, com contraste por tamanho e peso.
- Etiqueta âmbar de horário sobre a foto, igual em toda a página.
- Botões em pílula e fotos com cantos de 14 a 20 px.
- Barra de navegação ao alcance do polegar no celular.

## Colors
Verde-garrafa e branco com um único ponto quente, o âmbar da etiqueta.

### Primary
- **Garrafa** (#123d30): painel da sugestão, botão principal, pontos e grupos do mapa. No tema escuro o botão principal inverte para #cfe6da com texto #0f2a21.
- **Garrafa claro** (#1f5644): botões secundários dentro do painel e passagem do mouse.

### Secondary
- **Etiqueta** (#f6bb42, texto #2a1c00): horário de quem está aberto, ponto escolhido no mapa e coração marcado no painel.

### Tertiary
- **Coração** (#d23f2b): lugar guardado na lista.
- **Estrela** (#c98a06, no escuro #f6bb42): só o ícone da nota.

### Neutral
- **Papel** (#ffffff, no escuro #0e1512): fundo.
- **Tinta** (#14211c, no escuro #ecf2ee): texto.
- **Tinta suave** (#54635c, no escuro #a3b3ab): tipo, bairro, preço e apoio.
- **Vidro** (#eef3f0, no escuro #1a2520): busca, filtros, avisos e rodapé.
- **Linha** (#dde5e0, no escuro #26332d): divisórias.

### Named Rules
**A Regra da Etiqueta.** Âmbar em etiqueta quer dizer aberto agora. Fechado ou sem horário usa etiqueta neutra.
**A Regra da Foto.** A cor forte da página vem da comida. A interface não disputa com ela.

## Typography
**Display / Body / Label Fonts:** Onest, com system-ui de reserva. Sem serifa, redonda o bastante para o tom informal e firme em tamanhos pequenos.

### Hierarchy
- **Display** (600, 3.25rem, 1.02, -0.04em): "Bora de [lugar]?". Cai para 2.5rem em nomes longos e 2rem no celular.
- **Headline** (600, 1.625rem, 1.12): título de seção, 1.375rem no celular. O título dos resultados usa 2.25rem.
- **Title** (600, 1.0625rem, 1.25): nome do lugar na ficha.
- **Body** (400, 1rem, 1.5): descrições, no máximo 72 caracteres por linha.
- **Label** (600, 0.9375rem): botões e filtros. A etiqueta usa 0.875rem.

## Layout
Conteúdo de até 1320 px, com margem de 16 a 40 px. Seções separadas por 52 px, 36 px no celular. Ocasiões em cinco colunas no computador e, no celular, uma larga e quatro quadradas. Fileiras rolam de lado e deixam a próxima ficha aparecendo. A partir de 1100 px os resultados ficam em duas colunas de fichas ao lado do mapa fixo. Abaixo de 1100 px, lista e mapa se alternam. Abaixo de 900 px a navegação desce para a barra fixa. Abaixo de 700 px a ficha vira linha, com foto de 104 px.

## Elevation & Depth
Superfícies planas. Sombra só no que flutua sobre outro conteúdo.

**Shadow Vocabulary**
- `0 6px 20px #0a120e47`: botão flutuante de mapa e lista.
- `0 8px 28px #0a120e40`: ficha sobre o mapa.
- `-12px 0 48px #0a120e40`: painel de detalhes.

## Shapes
Pílula para tudo que se toca, 14 px para fotos, 16 px para blocos de escolha, 20 px para painel e mapa, 8 px para etiquetas. Ícones Tabler de traço 1,75.

## Components

### Buttons
Pílulas de 44 px, 50 px nas ações principais. A principal é "Chegar", em verde-garrafa, ou branca dentro do painel verde. Passagem do mouse escurece um tom, o toque reduz para 97% e o foco mostra anel azul de 3 px.

### Chips
Filtros em pílula cinza-esverdeada. Ligado fica verde-garrafa. Seletor em uso ganha contorno verde de 2 px.

### Cards
Foto, etiqueta de horário, nome com nota, tipo com bairro e preço, e o que pedir. A ficha inteira abre os detalhes. O coração fica separado.

### Inputs
Busca em pílula com lupa à esquerda e botão de limpar. Filtra enquanto a pessoa digita.

### Navigation
No computador, Mapa, Sortear e Minha lista no topo. No celular, barra inferior com Início, Mapa, Sortear e Minha lista.

### Signature Component: a sugestão
Foto e painel verde com "Bora de [lugar]?", uma linha sobre a casa, nota, bairro e preço, "Chegar" e "Sortear outro". A nova foto entra varrendo da direita em 550 ms. Com movimento reduzido, troca direto.

## Do's and Don'ts

### Do:
- **Do** avisar "Foto ilustrativa" sempre que a foto não for da casa.
- **Do** escolher foto do mesmo tipo de comida e variar entre fichas vizinhas.
- **Do** manter alvos de toque com pelo menos 44 px.
- **Do** registrar a origem de cada foto em `fotos/CREDITOS.md`.

### Don't:
- **Don't** voltar aos desenhos de comida em blocos coloridos da versão anterior.
- **Don't** usar âmbar em etiqueta de lugar fechado.
- **Don't** publicar foto de casa ou de terceiros sem autorização.
