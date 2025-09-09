# Primeira Página

!<img width="481" height="843" alt="image" src="https://github.com/user-attachments/assets/959c157e-dc4b-4260-ac26-2c979dbcee13" />


A primeira página irá mostrar um texto sobre o aplicativo e os jogos inspirações que tivemos para nosso jogo, ao entrar irá aparecer as capas dos jogos de `Mad Max` e `Uncharted`. O usuário por meio de um carrossel poderá escolher qual jogo quer ver, ao clicar na imagem, que funciona como um button, o usuário irá para a tela que fala mais sobre o jogo escolhido.

---

## Widgets
- Button: <br>
A função serve para, quando o usuário clicar no botão, o mesmo será levado para outra pagina.<br>
Para trocar a página, utilizamos das rotas utilizadas no script [MAIN](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#main-sem-alterações), que foi chamada utilizando a classe [JOGOCARD](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#jogocard-sem-alteração), assim auxiliando na mudança de páginas.

# Página dos jogos

<img width="481" height="929" alt="image" src="https://github.com/user-attachments/assets/451a1082-eb81-48c8-bd9d-0fa9a88453bf" />
<img width="482" height="933" alt="image" src="https://github.com/user-attachments/assets/fd1ffb79-add7-420b-a66a-b66686615425" />


Nessas páginas será onde vai ter as informações sobre os jogos. Na parte de cima irá ter um button em forma de X que volta para a pagina inicial e um pouco mais abaixo irá ter a capa do jogo, direção/produção, gênero, lançamento, designer, escritor, programador, artista e compositor. Na parte do meio aparecerá a sinopse do jogo, na parte de baixo irá ter os hiperlinks que levam ao site da empresa e ao trailer do jogo, além de ter um carrossel de imagem do jogo.

## Widgets

- Button: <br>
A função serve para, quando o usuário clicar no botão, o mesmo será levado para outra pagina, como o trailer e a empresa dos respectivos jogos.<br>

- Hiperlink: <br>
Uma função que serve como um caminho para o usuário ser levado para outra página que é referenciada no texto.

Para a funcionalidade do botão e hyperlink, primeiramente guardamos as informações dos links pelo [JSON](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#arquivo-json), e logo em seguida utilizamos disto para efetuar a utilidade do botão em nossa classe [JOGODETALHE](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#jogodetalhe-sofreu-atualizações) assim sendo chamada no script [PAGINAMADMAX OU PAGINAUNCHARTED](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#paginamadmax--paginauncharted-sofreu-alterações) pelo método `"links"`.

- Carrossel: <br>
Serve para colocar imagens ou textos em um lugar da aplicação sem ocupar muito espaço, para ver as outras imagens/textos o usuário precisa arrastar para ver. <br>
O carrossel armazena novamente as imagens guardadas dentro do flutter utilizando o arquivo [JSON](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#arquivo-json) para facilitar o a manipulação. E logo em seguida foi criado um método `_buildGaleria` no script [PAGINADETALHE](https://github.com/DanielCarvalhoS/ProjetoFlutter-G13/wiki/(AGORA-COM-JSON)-Protótipo-Aplicativo#jogodetalhe-sofreu-atualizações) e assim chamado no script dos jogos. 

- Hiperlink: <br>
Uma função que serve como um caminho para o usuário ser levado para outra página que é referenciada no texto.

## NAVEGAÇÃO

<img width="1292" height="872" alt="image" src="https://github.com/user-attachments/assets/d90d4028-5386-4beb-b59f-df9711204993" />
