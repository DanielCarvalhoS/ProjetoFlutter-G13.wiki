# NOVO SCRIPT (Adição de classes)

```csharp

import 'package:flutter/material.dart';

class JogoCard extends StatelessWidget {
  final String titulo;
  final String imagem;
  final String descricao;
  final String rota;

  const JogoCard({
    super.key,
    required this.titulo,
    required this.imagem,
    required this.descricao,
    required this.rota,
  });

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        SizedBox(
          width: 170,
          height: 280,
          child: Image.asset(imagem),
        ),
        InkWell(
          onTap: () {
            Navigator.pushNamed(context, rota);
          },
          child: Column(
            children: [
              Text(
                titulo,
                style: const TextStyle(
                  color: Color.fromRGBO(178, 33, 33, 1),
                  fontSize: 24,
                  fontWeight: FontWeight.bold,
                ),
              ),
              Text(
                descricao,
                textAlign: TextAlign.center,
              ),
            ],
          ),
        )
      ],
    );
  }
}

```

---

A classe `JogoCard` é um widget personalizado do tipo `StatelessWidget`, ou seja, é uma interface que não muda seu conteúdo durante a execução. Ela representa um card visual que exibe informações resumidas de um jogo, como a imagem, o título, uma descrição e a capacidade de navegar para outra tela ao ser clicado.

Ela recebe quatro parâmetros obrigatórios: titulo (que será exibido como o nome do jogo), imagem (caminho para a imagem do jogo nos assets), descrição (uma breve descrição do jogo) e rota (que define para qual rota o aplicativo deve navegar ao clicar no card.).

Visualmente, o `JogoCard` é construído como uma coluna vertical. Na parte de cima, há uma imagem exibida com tamanho fixo (largura 170 e altura 280). Logo abaixo, há uma área clicável criada com o widget `InkWell` (faz o nome do jogo ser "clicável"). Dentro dessa área há mais dois textos: o título do jogo com destaque (cor vermelha escura, tamanho grande e em negrito) e logo abaixo, a descrição centralizada.

Quando o usuário toca no card, o método `Navigator.pushNamed(context, rota)` é acionado, levando-o para a tela definida pela rota informada no parâmetro.

Esse widget foi criado para facilitar a reutilização do mesmo padrão de apresentação em vários lugares do aplicativo, especialmente na página inicial, onde vários jogos são listados.

---

```csharp

import 'package:flutter/material.dart';

class JogoDetalhes extends StatelessWidget {
  final String titulo;
  final String imagemPrincipal;
  final String sinopse;
  final Map<String, String> info;
  final VoidCallback? onClose;
  final List<String> imagensGaleria;

  const JogoDetalhes({
    super.key,
    required this.titulo,
    required this.imagemPrincipal,
    required this.sinopse,
    required this.info,
    this.onClose,
    required this.imagensGaleria,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            // Header
            Container(
              color: const Color.fromRGBO(178, 33, 33, 1),
              padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 5),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  const Text(
                    'DBC',
                    style: TextStyle(
                      fontSize: 28,
                      color: Colors.white,
                      fontWeight: FontWeight.bold,
                      fontFamily: 'Buran USSR',
                    ),
                  ),
                  IconButton(
                    icon: const Icon(Icons.close, color: Colors.white, size: 30),
                    onPressed: onClose ?? () => Navigator.pop(context),
                  )
                ],
              ),
            ),

            // Título
            Text(
              titulo,
              style: const TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
                color: Color.fromRGBO(178, 33, 33, 1),
              ),
            ),

            // Imagem principal
            Image.asset(imagemPrincipal, width: 200, height: 250),
            const SizedBox(height: 15),

            // Informações
            Padding(
              padding: const EdgeInsets.all(5),
              child: RichText(
                text: TextSpan(
                  children: info.entries.map((entry) => [
                    TextSpan(
                      text: '${entry.key}: ',
                      style: const TextStyle(color: Colors.red),
                    ),
                    TextSpan(
                      text: '${entry.value}\n',
                      style: const TextStyle(color: Colors.black),
                    ),
                  ]).expand((e) => e).toList(),
                ),
              ),
            ),

            // Sinopse
            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(8),
              color: const Color.fromRGBO(178, 33, 33, 1),
              child: Text(
                'SINOPSE:\n$sinopse',
                style: const TextStyle(color: Colors.white, fontSize: 15),
              ),
            ),

            const SizedBox(height: 10),

            // Botões
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(
                  onPressed: () {},
                  child: const Text(
                    'TRAILER',
                    style: TextStyle(
                      color: Color.fromRGBO(178, 33, 33, 1),
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
                const SizedBox(width: 80),
                ElevatedButton(
                  onPressed: () {},
                  child: const Text(
                    'EMPRESA',
                    style: TextStyle(
                      color: Color.fromRGBO(178, 33, 33, 1),
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
              ],
            ),

            const SizedBox(height: 10),

            // Galeria
            SizedBox(
              height: 200,
              child: ListView.separated(
                scrollDirection: Axis.vertical,
                itemCount: imagensGaleria.length,
                itemBuilder: (context, index) => Image.asset(
                  imagensGaleria[index],
                  width: 150,
                  fit: BoxFit.cover,
                ),
                separatorBuilder: (_, __) => const SizedBox(height: 8),
              ),
            ),

            const SizedBox(height: 20),
          ],
        ),
      ),
    );
  }
}

```

Começamos com um widget chamado `Scaffold`(é a estrutura visual básica que fornece uma estrutura para a implementação do Material Design em um aplicativo.), sendo a base estrutural de uma tela no Flutter. Ele serve como um “esqueleto” onde podemos posicionar os elementos do Material Design, como o aplicativo bar, corpo, botões flutuantes, etc.

Dentro dele, usamos um `SingleChildScrollView`, o qual é um widget que permite a rolagem da tela quando o conteúdo é maior que a altura disponível. Isso é útil para garantir que todos os elementos possam ser vistos mesmo em telas menores.

Dentro desse scroll, temos uma `Column` (ou seja, os elementos são organizados verticalmente).


**Header (Cabeçalho)**

Logo no início, temos um Container com cor de fundo vermelha escura (representando a identidade visual da marca), que envolve uma Row (linha horizontal) com espaçamento entre os elementos `(mainAxisAlignment: spaceBetween)`. À esquerda temos o nome “DBC”, escrito em uma fonte personalizada e em negrito. À direita, um `IconButton` com um ícone de “fechar” (ícone de X branco). Ao tocar nesse botão, o usuário volta para a tela anterior `(Navigator.pop)`, a menos que uma função personalizada seja passada via `onClose`.


**Título do jogo**

Após o cabeçalho, mostramos o nome do jogo com um `Text`, estilizado com fonte grande, em negrito e da mesma cor vermelha escura, destacando o título principal da tela.


**Imagem Principal**

Depois vem a imagem principal do jogo, carregada com o Image.asset (pegando a imagem de dentro da pasta assets). Ela é exibida em um tamanho fixo (200×250), centralizada na tela.


**Informações**

A seguir temos um Padding, que adiciona espaçamento interno, e dentro dele um RichText, que permite montar um texto com várias formatações. Ele percorre o Map<String, String> chamado info e para cada par de chave e valor (ex: “Direção: Fulano”), exibe a chave em vermelho e o valor em preto. Isso cria uma listagem visual organizada das informações importantes do jogo (como direção, estúdio, gênero, etc.).


**Sinopse**

Logo abaixo, colocamos a sinopse em um Container vermelho-escuro com `padding` para dar espaço interno. O texto é escrito em branco e um pouco menor. A palavra “SINOPSE” aparece em letras maiúsculas, seguida da descrição do jogo.


**Botões**

Depois temos uma Row(um widget que organiza seus widgets filhos em uma linha horizontal.) centralizada que possui dois `ElevatedButtons`. Um com o texto “TRAILER” e outro com “EMPRESA”. Ambos têm o texto em vermelho-escuro e estilo negrito. Eles estão prontos para serem utilizados com alguma ação (como abrir um vídeo ou levar para outra página), embora no momento estejam com ações vazias `(onPressed: () {})`.


**Galeria de Imagens**

A seguir temos a seção de galeria. Um `SizedBox` com altura fixa (200) envolve um `ListView.separated` com rolagem vertical. Ele percorre a lista `imagensGaleria` e exibe cada imagem com largura de 150 pixels e ajuste automático (via `fit: BoxFit.cover`). As imagens são separadas umas das outras com um SizedBox de 8 pixels de altura, criando um visual limpo e bem espaçado.


**Espaçamento Final**

Por fim, usamos um `SizedBox(height: 20)` apenas para dar um espaço visual ao final da tela, impedindo que o último item fique “colado” ao rodapé.
Esse componente `JogoDetalhes` é bem modular e foi criado justamente para facilitar a reutilização da estrutura. Basta passar os dados do jogo (como título, sinopse, imagens e informações) que ele monta automaticamente a tela com tudo organizado.