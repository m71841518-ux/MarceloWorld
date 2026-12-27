MARCELO WORLD - projeto homebrew para Nintendo DS/DSi
====================================================

Este ZIP contem o codigo-fonte atualizado do prototipo. Ele foi pensado para
um menu de jogos no estilo de uma plataforma de experiencias, adaptado a tela
e aos botoes do Nintendo DS/DSi.

O que esta versao implementa no codigo:
- Menu inicial com 31 experiencias listadas, incluindo "Roube uma Carta".
- Saldo inicial de 8.000.000 Robux ficticios.
- Navegacao pela lista com direcional e paginas com esquerda/direita.
- Tela de demonstracao de experiencia; direcional move e A pula.
- Loja com passes e emotes compraveis usando a moeda ficticia.
- Tela de avatar com contador/catalogo numerado de 900 skins.
- Perfil do jogador.

IMPORTANTE - limites reais:
- Isto NAO e o Roblox oficial e nao conecta aos servidores Roblox.
- Os titulos listados sao atalhos/ideias; este prototipo nao inclui os jogos
  originais nem seus mapas, modelos, personagens ou servidores.
- As 900 skins sao um catalogo numerado de demonstracao, nao 900 modelos
  graficos completos. A loja e as experiencias ainda precisam de arte e conteudo.
- A tela usa o console de texto da libnds; ainda nao e a interface grafica
  escura da imagem de referencia e nao possui graficos 3D.

COMPILACAO
Requer devkitPro, devkitARM e libnds instalados e configurados.
No terminal do ambiente devkitPro, entre na pasta MarceloWorld_DSi e rode:
    make
Se a compilacao terminar sem erros, o arquivo MarceloWorld.nds sera criado.
Copie o .nds para o cartao SD e abra pelo TWiLight Menu++.

CONTROLES
Menu: cima/baixo escolhem; esquerda/direita mudam a pagina; A abre jogo;
X abre loja; Y abre avatar; B abre perfil; START inicia o jogo selecionado.
Experiencia: direcional move; A pula; X abre loja; B ou START volta.
Loja: cima/baixo escolhem; esquerda/direita alternam passes/emotes; A compra;
B volta. As compras usam Robux ficticios do prototipo.
Avatar: esquerda/direita muda pagina; cima/baixo escolhem skin; A equipa;
X abre loja; B volta.
