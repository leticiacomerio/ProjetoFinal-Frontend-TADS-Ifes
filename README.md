# Projeto Final - Frontend TADS Ifes
Site institucional - Leds - Laboratório de Extensão em Desenvolvimento de Soluções
Sobre
Este é o projeto final da disciplina de Desenvolvimento Front End I da Graduação Tecnológica de Análise e Desenvolvimento de Sistemas.
Tema: site institucional do Leds, laboratório do Ifes Campus Serra, com estética de computação vintage.
Público: estudantes, professores e possíveis parceiros do laboratório.
Objetivo: apresentar quem é o Leds, o que faz e como as equipes se organizam, e permitir o contato por formulário.
Planejamento
Layout: docs/esboco.jpg
Paleta: #1F5C3F (principal), #B8471A (secundária), #EDE4CC (fundo), #1E1B16 (texto)
Cores de apoio: #102018 (tela do terminal), #7CFFA0 (fósforo verde), #FFFAEB (janelas)
Tipografia: títulos em VT323; textos em IBM Plex Mono
Visual: Bootstrap 5, porque o grid e os componentes resolvem a responsividade e o CSS próprio dá a cara retrô.
Ferramenta

Bootstrap 5.3.3, carregado por CDN antes do css/style.css, para que o CSS próprio possa ajustar o framework.

Layout

O grid do Bootstrap (container, row e colunas) organiza as seções e os cards:

Cards de "O que fazemos" e "Equipe": col-12 col-md-6 col-lg-4 (1 coluna no celular, 2 no tablet, 3 no computador).
Abertura e "Quem somos": col-12 col-lg-6 (duas colunas no computador). Na abertura, o texto ocupa a linha inteira (col-12), acima da ilustração e do terminal.
Contato: col-12 col-lg-4 para os dados e col-12 col-lg-8 para o formulário.
Componentes

Do Bootstrap, ajustados ao tema:

Navbar: acesso fixo às quatro seções, recolhida no celular.
Cards: apresentam os eixos de atuação e as equipes como janelas de um sistema antigo.
Accordion: mostra os três campi sem alongar a página.
Dropdown: escolha do assunto no formulário.
Alerta: retorno do envio do formulário.
CSS próprio

O css/style.css aplica a paleta e a tipografia e personaliza o framework: barras de título nas janelas, bordas retas, sombras sólidas, terminal verde, fundo quadriculado na abertura e listras de tela nas seções escuras.

Reset

Não há reset próprio: o Bootstrap já normaliza os estilos com o Reboot.

Media query

Além das classes responsivas do Bootstrap, o css/style.css tem:

@media (max-width: 575.98px): reduz títulos e espaçamentos, reorganiza os números do laboratório e deixa o botão de envio com a largura toda.
@media (prefers-reduced-motion: reduce): desliga o cursor piscante para quem prefere menos animação.
Elementos visuais (escolha e uso)
Ilustrações em pixel art (1200px na abertura e 600px nos cards, abaixo de 500 KB cada): reforçam o tema retrô sem usar fotos do site atual.
Terminal verde (abertura): apresenta missão, visão e valores como comandos.
Tecnologias

HTML, CSS, JavaScript e Bootstrap 5.3.3 (via CDN). Fontes do Google Fonts. É preciso estar conectado à internet para carregar o framework e as fontes.

Funcionalidades em JavaScript (e onde testar)
Validação do formulário: seção Contato, enviar com campos vazios, só com espaços ou com e-mail sem @.
Mensagem de agradecimento com o nome: seção Contato, enviar preenchido.
Terminal interativo: abertura, clicar em "missao", "visao" ou "valores".
Ver mais / ver menos: seção O que fazemos, botão de cada card.
Botão "Voltar ao topo": rolar a página para baixo.
Contador de caracteres: seção Contato, digitar no campo Mensagem.
Assunto escolhido no dropdown: seção Contato, abrir o campo Assunto e marcar uma opção.
Como abrir

Descompacte o .zip e abra o arquivo index.html no navegador.

Créditos e apoio
Imagens: ilustrações em pixel art, favicon e esboço criados para este trabalho com Python (biblioteca Pillow: https://pillow.readthedocs.io/), com apoio de IA.
Fontes: VT323 e IBM Plex Mono (Google Fonts: https://fonts.google.com/).
Informações sobre o Leds: https://leds.dev.br/ (início, institucional, equipes e contato), consultado em dezembro de 2026.
Apoio usado: documentação do Bootstrap 5 (https://getbootstrap.com/docs/5.3/); IA (Claude) para planejar, escrever o código e os textos, criar as imagens e testar.
