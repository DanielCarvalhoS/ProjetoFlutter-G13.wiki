
# ARQUIVO JSON

```Csharp

[
  { 
    "titulo": "UNCHARTED",
    "imagemPrincipal": "assets/Uncharted.jpg",
    "sinopse": "Assuma o papel de Nathan Drake e embarque em uma jornada épica por ruínas antigas e civilizações esquecidas. Em Uncharted, a narrativa cinematográfica se une à jogabilidade envolvente para entregar uma das maiores aventuras do mundo dos games.",
    "info": {
      "Direção/Produção": "Amy Hennig e Richard Lemarchand",
      "Desenvolvedora": "Naughty Dog",
      "Lançamento": "7 de dezembro de 2007",
      "Compositor": "Greg Edmonson",
      "Designer": ["Richard Lemarchand", "Hirokazu Yasuhara", "Neil Druckmann"],
      "Escritor": ["Amy Hennig", "Neil Druckmann", "Josh Scherr"],
      "Programador": ["Pål-Kristian Engstad", "Dan Liebgold", "Travis McIntosh"],
      "Gênero": ["Ação", "Aventura"]
    },
    "imagensGaleria": [
      "assets/NathanDrake.jpg",
      "assets/NathanDrake2.jpg",
      "assets/NathanDrake3.jpg",
      "assets/NathanDrake4.jpg",
      "assets/NathanDrake5.jpg"
    ],
    "links": {
      "trailer": "https://youtu.be/E9dqi2fmnFw?si=nuUFhEXtXZZ23teP",
      "empresa": "https://www.naughtydog.com"
    }
  },
  {
    "titulo": "MAD MAX",
    "imagemPrincipal": "assets/Madmax.jpg",
    "sinopse": "Torne-se Mad Max, um guerreiro solitário em um mundo selvagem pós-apocalíptico onde carros são a chave para a sobrevivência. Neste jogo de mundo aberto em terceira pessoa repleto de ação, você precisa lutar para sobreviver na Wasteland usando técnicas de combate a pé, ou no volante, contra gangues de bandidos ferozes.",
    "info": {
      "Direção/Produção": "Franke Rooke e John Fuller",
      "Empresa/Estúdio": "Avalanche Studios",
      "Gênero": ["Ação-aventura"],
      "Lançamento": "10 de setembro de 2015",
      "Compositor": "Mats Lundgren",
      "Designer": "Magnus Nedfors",
      "Escritor": "Odd Ahlgren",
      "Programador": "Fredrik Lönn"
    },
    "imagensGaleria": [
      "assets/MadmaxImg1.jpg",
      "assets/MadMaxImg2.jpg",
      "assets/MadMaxImg3.jpg",
      "assets/MadMaxImg4.jpg",
      "assets/MadMaxImg5.jpg"
    ],
    "links": {
      "trailer": "https://youtu.be/9hDPmTvqob0?si=dzImFnDUtOdKhfON",
      "empresa": "https://avalanchestudios.com/"
    }
  }
]

```
Este abaixo é o arquivo `"jogos.json"`. Ele funciona para armazenar todos os dados e informações dos jogos Uncharted Drakes Fortune e MadMax. Ele auxilia deixando o script mais fácil e maleável, além de permitir uma programação mais rápido.

Dentro dele temos os seguintes campos:

- titulo: Nome do jogo.
- imagemPrincipal: Caminho da imagem principal nos assets.
- sinopse: Texto descritivo sobre o jogo.
- info: Informações adicionais (direção, lançamento, compositor, gênero, etc.).
- imagensGaleria: Lista de imagens adicionais para compor a galeria.
- links: URLs externas (trailer no YouTube e site da empresa).

---

# CARREGARJSON (NOVO SCRIPT)


```csharp

import 'dart:convert';
import 'package:flutter/services.dart';
import 'informjogos.dart';

Future<Jogo> carregarJogo(int index) async {
  final String jsonString = await rootBundle.loadString('assets/json/jogos.json');
  final List<dynamic> jsonList = jsonDecode(jsonString);
  return Jogo.fromJson(jsonList[index]);
}

```

Esse script é responsável por ler e decodificar o arquivo JSON dentro do app Flutter. Ele usa o rootBundle.loadString() para carregar o arquivo jogos.json, converter o texto JSON em lista (jsonDecode) e cria um objeto da classe Jogo a partir do índice informado.

Exemplo:

- carregarJogo(0) → Carrega Uncharted.

- carregarJogo(1) → Carrega Mad Max.

---

# INFORMJOGOS (NOVO SCRIPT)

```csharp

class Jogo {
  final String titulo;
  final String imagemPrincipal;
  final String sinopse;
  final Map<String, dynamic> info;
  final List<String> imagensGaleria;
  final Map<String, String> links;

  Jogo({
    required this.titulo,
    required this.imagemPrincipal,
    required this.sinopse,
    required this.info,
    required this.imagensGaleria,
    required this.links,
  });

  /// Cria objeto a partir de JSON
  factory Jogo.fromJson(Map<String, dynamic> json) {
    return Jogo(
      titulo: json['titulo'],
      imagemPrincipal: json['imagemPrincipal'],
      sinopse: json['sinopse'],
      info: Map<String, dynamic>.from(json['info']),
      imagensGaleria: List<String>.from(json['imagensGaleria']),
      links: Map<String, String>.from(json['links']),
    );
  }

  /// Converte o objeto novamente em JSON
  Map<String, dynamic> toJson() {
    return {
      "titulo": titulo,
      "imagemPrincipal": imagemPrincipal,
      "sinopse": sinopse,
      "info": info,
      "imagensGaleria": imagensGaleria,
      "links": links,
    };
  }

  /// Retorna o campo info já convertido em Map<String, String>
  Map<String, String> getInfoAsString() {
    return info.map((k, v) =>
        MapEntry(k, v is List ? v.join(", ") : v.toString()));
  }

  /// Recupera um link específico (ex: trailer ou empresa)
  String? getLink(String chave) {
    return links[chave];
  }
}


```

Aqui está definido o modelo de dados do jogo:

`O Dynamic é um tipo especial que aceita qualquer valor.`

- titulo, imagemPrincipal, sinopse: textos básicos.
- info: mapa de informações adicionais (pode conter strings ou listas).
- imagensGaleria: lista de caminhos de imagens.
- links: mapa com URLs externas (ex: trailer, site da empresa).
- factory Jogo.fromJson: transforma o JSON em um objeto Jogo


---

# JOGOCARD (SEM ALTERAÇÃO)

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
          child: _buildTituloDescricao(),
        ),
      ],
    );
  }
  Widget _buildTituloDescricao() {
    return Column(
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
    );
  }
}

```

A classe `JogoCard` é um widget personalizado do tipo `StatelessWidget`, ou seja, é uma interface que não muda seu conteúdo durante a execução. Ela representa um card visual que exibe informações resumidas de um jogo, como a imagem, o título, uma descrição e a capacidade de navegar para outra tela ao ser clicado.

Ela recebe quatro parâmetros obrigatórios dentro do método `_buildTituloDescricao():` titulo (que será exibido como o nome do jogo), imagem (caminho para a imagem do jogo nos assets), descrição (uma breve descrição do jogo) e rota (que define para qual rota o aplicativo deve navegar ao clicar no card.).

Visualmente, o `JogoCard` é construído como uma coluna vertical. Na parte de cima, há uma imagem exibida com tamanho fixo (largura 170 e altura 280). Logo abaixo, há uma área clicável criada com o widget `InkWell` (faz o nome do jogo ser "clicável"). Dentro dessa área há mais dois textos: o título do jogo com destaque (cor vermelha escura, tamanho grande e em negrito) e logo abaixo, a descrição centralizada.

Quando o usuário toca no card, o método `Navigator.pushNamed(context, rota)` é acionado, levando-o para a tela definida pela rota informada no parâmetro.

Esse widget foi criado para facilitar a reutilização do mesmo padrão de apresentação em vários lugares do aplicativo, especialmente na página inicial, onde vários jogos são listados.

---

# JOGODETALHE (SOFREU ATUALIZAÇÕES)

```csharp

import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';

class JogoDetalhes extends StatelessWidget {
  final String titulo;
  final String imagemPrincipal;
  final String sinopse;
  final Map<String, String> info;
  final VoidCallback? onClose;
  final List<String> imagensGaleria;
  final Map<String, String> links;

  const JogoDetalhes({
    super.key,
    required this.titulo,
    required this.imagemPrincipal,
    required this.sinopse,
    required this.info,
    this.onClose,
    required this.imagensGaleria,
    required this.links,

  });
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            _buildHeader(context),
            _buildTitulo(),
            _buildImagemPrincipal(),
            const SizedBox(height: 15),
            _buildInformacoes(),
            _buildSinopse(),
            const SizedBox(height: 10),
            _buildBotoes(),
            const SizedBox(height: 10),
            _buildGaleria(),
            const SizedBox(height: 20),
          ],
        ),
      ),
    );
  }
  /// Cabeçalho vermelho com título e botão de fechar
  Container _buildHeader(BuildContext context) {
    return Container(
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
    );
  }
  /// Título principal do jogo
  Text _buildTitulo() {
    return Text(
      titulo,
      style: const TextStyle(
        fontSize: 25,
        fontWeight: FontWeight.bold,
        color: Color.fromRGBO(178, 33, 33, 1),
      ),
    );
  }
  /// Imagem principal do jogo
  Image _buildImagemPrincipal() {
    return Image.asset(imagemPrincipal, width: 200, height: 250);
  }
  /// Informações como diretor, gênero etc.
  Padding _buildInformacoes() {
    return Padding(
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
    );
  }
  /// Sinopse do jogo
  Container _buildSinopse() {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(8),
      color: const Color.fromRGBO(178, 33, 33, 1),
      child: Text(
        'SINOPSE:\n$sinopse',
        style: const TextStyle(color: Colors.white, fontSize: 15),
      ),
    );
  }
  /// Botões de ação
  Row _buildBotoes() {
  return Row(
    mainAxisAlignment: MainAxisAlignment.center,
    children: [
      ElevatedButton(
        onPressed: () async {
          final url = Uri.parse(links["trailer"] ?? "");
          if (await canLaunchUrl(url)) {
            await launchUrl(url, mode: LaunchMode.externalApplication);
          }
        },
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
        onPressed: () async {
          final url = Uri.parse(links["empresa"] ?? "");
          if (await canLaunchUrl(url)) {
            await launchUrl(url, mode: LaunchMode.externalApplication);
          }
        },
        child: const Text(
          'EMPRESA',
          style: TextStyle(
            color: Color.fromRGBO(178, 33, 33, 1),
            fontWeight: FontWeight.bold,
          ),
        ),
      ),
    ],
  );
}
  /// Galeria de imagens
  SizedBox _buildGaleria() {
    return SizedBox(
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
    );
  }
}

```

- Começamos com um widget chamado `Scaffold`(é a estrutura visual básica que fornece uma estrutura para a implementação do Material Design em um aplicativo.), sendo a base estrutural de uma tela no Flutter. Ele serve como um “esqueleto” onde podemos posicionar os elementos do Material Design, como o aplicativo bar, corpo, botões flutuantes, etc.

Dentro dele, usamos um `SingleChildScrollView`, o qual é um widget que permite a rolagem da tela quando o conteúdo é maior que a altura disponível. Isso é útil para garantir que todos os elementos possam ser vistos mesmo em telas menores.

Dentro desse scroll, temos uma `Column` (ou seja, os elementos são organizados verticalmente).


**Header (Cabeçalho) _buildHeader(BuildContext context)**

- Logo no início, temos um Container com cor de fundo vermelha escura (representando a identidade visual da marca), que envolve uma Row (linha horizontal) com espaçamento entre os elementos `(mainAxisAlignment: spaceBetween)`. À esquerda temos o nome “DBC”, escrito em uma fonte personalizada e em negrito. À direita, um `IconButton` com um ícone de “fechar” (ícone de X branco). Ao tocar nesse botão, o usuário volta para a tela anterior `(Navigator.pop)`, a menos que uma função personalizada seja passada via `onClose`.


**Título do jogo _buildTitulo()**

- Após o cabeçalho, mostramos o nome do jogo com um `Text`, estilizado com fonte grande, em negrito e da mesma cor vermelha escura, destacando o título principal da tela.


**Imagem Principal _buildImagemPrincipal()**

- Depois vem a imagem principal do jogo, carregada com o Image.asset (pegando a imagem de dentro da pasta assets). Ela é exibida em um tamanho fixo (200×250), centralizada na tela.


**Informações _buildInformacoes()**

- A seguir temos um Padding, que adiciona espaçamento interno, e dentro dele um RichText, que permite montar um texto com várias formatações. Ele percorre o Map<String, String> chamado info e para cada par de chave e valor (ex: “Direção: Fulano”), exibe a chave em vermelho e o valor em preto. Isso cria uma listagem visual organizada das informações importantes do jogo (como direção, estúdio, gênero, etc.).


**Sinopse buildSinopse()**

- Logo abaixo, colocamos a sinopse em um Container vermelho-escuro com `padding` para dar espaço interno. O texto é escrito em branco e um pouco menor. A palavra “SINOPSE” aparece em letras maiúsculas, seguida da descrição do jogo.


### Botões _buildBotoes() (SOFREU ALTERAÇÃO)

- Depois temos uma Row(um widget que organiza seus widgets filhos em uma linha horizontal.) centralizada que possui dois `ElevatedButtons`. Um com o texto “TRAILER” e outro com “EMPRESA”. Ambos têm o texto em vermelho-escuro e estilo negrito. Eles estão prontos para serem utilizados com alguma ação (como abrir um vídeo ou levar para outra página), embora no momento estejam com ações vazias `(onPressed: () {})`. 
`NOVIDADE: Os botões agora estão conectados ao JSON via links, permitindo abrir URLs externas.

Await: Só finaliza a função até que o Future complete e retorne os seus valores.


**Galeria de Imagens _buildGaleria()**

- A seguir temos a seção de galeria. Um `SizedBox` com altura fixa (200) envolve um `ListView.separated` com rolagem vertical. Ele percorre a lista `imagensGaleria` e exibe cada imagem com largura de 150 pixels e ajuste automático (via `fit: BoxFit.cover`). As imagens são separadas umas das outras com um SizedBox de 8 pixels de altura, criando um visual limpo e bem espaçado.


**Espaçamento Final**

- Por fim, usamos um `SizedBox(height: 20)` apenas para dar um espaço visual ao final da tela, impedindo que o último item fique “colado” ao rodapé.
Esse componente `JogoDetalhes` é bem modular e foi criado justamente para facilitar a reutilização da estrutura. Basta passar os dados do jogo (como título, sinopse, imagens e informações) que ele monta automaticamente a tela com tudo organizado.

---

# MAIN (SEM ALTERAÇÕES)


```csharp

import 'package:dbc_2/paginamadmax.dart';
import 'package:dbc_2/paginauncharted.dart';
import 'package:flutter/material.dart';
import 'package:dbc_2/paginainicial.dart';


void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'DBC Games',
      debugShowCheckedModeBanner: false,  
      initialRoute: '/',
      routes: {
        '/': (_) => const PaginaInicial(),
        '/madmax': (_) => const PaginaMadmax(),
        '/uncharted': (_) => const PaginaUncharted(),
      },
    );
  }
}

```

- De inicio importamos todas as outras páginas da nossa aplicação para assim fazermos a relação com o resto do nosso script. Além de importarmos o `flutter/material.dart`, que traz todos os widgets básicos pra usar no Flutter (como `Scaffold`, `MaterialApp`, `Text`, etc.)

`import 'package:dbc_2/paginainicial.dart';`

`import 'package:dbc_2/paginamadmax.dart';`

`import 'package:dbc_2/paginauncharted.dart';`

`import 'package:flutter/material.dart';`


Logo após vamos utilizar o runApp para iniciarmos o nosso flutter e exibirmos o nosso aplicativo.

`runApp(const MyApp());`

- Assim criamos a nossa classe MyApp que vai se tornar um `StatelessWidget`(Que é um Widget não possui estado mutável, ou seja, seu estado não pode ser alterado após a sua criação.) Afinal só queremos utilizar essa classe para organizar a ordem das nossa páginas. 
Ele configura o MaterialApp, que é o componente raiz do nosso código que vai especificar o `initialRoute:` '/': quer dizer que ele quer começar pelo caminho '/', nossa primeira página. 

- `routes:` é um map que relaciona caminhos específicos a determinados widgets.
Isso quer dizer que cada rota é uma página específica, por exemplo: `'/segunda'` que é o nome da rota, um caminho que nós escolhemos pra acessar a janela `"PaginaMadmax()"`. 

- `(_)` é o parâmetro que recebe o contexto, o BuildContext. Neste caso ele não é utilizado, por isso colocamos um underline pra dizer: "eu sei que ele existe, mas vou ignorá-la".

- `()=> PaginaMadmax()` é uma função anônima que cria e retorna o widget PaginaMadmax.


---

# PAGINAINICIAL (SEM ALTERAÇÃO)

 ```csharp

import 'package:dbc_2/classes/jogocard.dart';
import 'package:flutter/material.dart';


class PaginaInicial extends StatelessWidget {
  const PaginaInicial({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          Container(
            width: double.infinity,
            color: const Color.fromRGBO(178, 33, 33, 1),
            padding: const EdgeInsets.all(16),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: const [
                Text('DBC', style: TextStyle(color: Colors.white, fontSize: 50, fontFamily: "Buran USSR")),
                SizedBox(height: 20),
                Text('INSPIRAÇÕES', style: TextStyle(color: Colors.white, fontSize: 50, fontWeight: FontWeight.bold)),
                SizedBox(height: 10),
                Text(
                  'Temos aqui exemplos clássicos de jogos incríveis na qual usaremos em um futuro projeto, nomeado DBC (Distribuidora, buscando criatividade).',
                  style: TextStyle(color: Colors.white, fontSize: 20),
                ),
              ],
            ),
          ),
          Expanded(
            child: Container(
              color: Colors.white,
              padding: const EdgeInsets.all(16),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: const [
                  JogoCard(
                    titulo: 'Mad Max',
                    imagem: 'assets/Madmax.jpg',
                    descricao: 'Aventura Cinematográfica\nExploração\nAção',
                    rota: '/madmax',
                  ),
                  JogoCard(
                    titulo: 'Uncharted',
                    imagem: 'assets/Uncharted.jpg',
                    descricao: 'Aventura Cinematográfica\nExploração\nAção',
                    rota: '/uncharted',
                  ),
                ],
              ),
            ),
          )
        ],
      ),
    );
  }
}

```

- Começamos com o `widget Scaffold`, os quais são a base da tela e fornecem a estrutura visual para organizar o conteúdo, incluindo o body, que neste caso é o corpo da página. Dentro do Scaffold, temos um Column, que organiza os elementos da tela verticalmente, de cima para baixo.

**Cabeçalho Vermelho (Container)**
- Logo no topo temos um Container com cor vermelha escura, que ocupa toda a largura da tela `(double.infinity)` e possui padding de 16 (espaçamento interno). Dentro dele há um Column (coluna vertical) com alinhamento à esquerda `(crossAxisAlignment: CrossAxisAlignment.start)`, que organiza o seguinte conteúdo:

- O nome “DBC”, com fonte grande, branca e estilizada (Buran USSR);

- Um SizedBox para dar espaçamento de 20 pixels;

- O título “INSPIRAÇÕES”, em fonte grande, branca e negrito;

- Outro SizedBox para dar espaço de 10 pixels;

- Um parágrafo descritivo, explicando o propósito da tela — mostrar inspirações de jogos para um projeto chamado DBC.

- Esses textos foram todos colocados como const Text, o que é bom para desempenho já que o conteúdo não muda.


**Conteúdo Principal (Expanded com Row e Cartões de Jogo)**

Em seguida, usamos o `Expanded` — ele faz com que o conteúdo abaixo do cabeçalho ocupe o espaço restante da tela, adaptando-se ao tamanho da tela.

Dentro do Expanded, temos outro Container, agora com fundo branco e padding de 16, para evitar que o conteúdo fique colado nas bordas.

Dentro desse container há um Row (linha horizontal) com alinhamento centralizado e espaçamento uniforme entre os filhos `(mainAxisAlignment: MainAxisAlignment.spaceEvenly)`. Dentro dele, temos dois `widgets JogoCard`, organizados lado a lado.


**JogoCard**

- Cada JogoCard representa um jogo clicável, com:

- titulo: O nome do jogo (ex: “Mad Max”);

- imagem: Caminho da imagem localizada na pasta assets;

- descricao: Texto de descrição (com quebras de linha);

- rota: Nome da rota para onde o aplicativo deve navegar ao clicar.

Esse widget é um componente reutilizável que você importou do arquivo `jogocard.dart`, permitindo que você adicione novos jogos somente criando novos `JogoCards` com as informações necessárias.

---

# PAGINAMADMAX & PAGINAUNCHARTED (SOFREU ALTERAÇÕES)

```csharp

import 'package:flutter/material.dart';
import 'package:dbc_2/classes/jogodetalhe.dart';
import 'package:dbc_2/classes/carregarjson.dart';
import 'package:dbc_2/classes/informjogos.dart';

class PaginaMadmax extends StatelessWidget {
  const PaginaMadmax({super.key});

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<Jogo>(
      future: carregarJogo(1), // índice 1 → Mad Max
      builder: (context, snapshot) {
        if (!snapshot.hasData) {
          return const Center(child: CircularProgressIndicator());
        }
        final jogo = snapshot.data!;
        return JogoDetalhes(
          titulo: jogo.titulo,
          imagemPrincipal: jogo.imagemPrincipal,
          sinopse: jogo.sinopse,
          info: jogo.info.map((k, v) =>
              MapEntry(k, v is List ? v.join(", ") : v.toString())),
          imagensGaleria: jogo.imagensGaleria,
          links: jogo.links,
        );
      },
    );
  }
}

```

```csharp

import 'package:flutter/material.dart';
import 'package:dbc_2/classes/jogodetalhe.dart';
import 'package:dbc_2/classes/carregarjson.dart';
import 'package:dbc_2/classes/informjogos.dart';

class PaginaUncharted extends StatelessWidget {
  const PaginaUncharted({super.key});

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<Jogo>(
      future: carregarJogo(0), // índice 0 → Uncharted
      builder: (context, snapshot) {
        if (!snapshot.hasData) {
          return const Center(child: CircularProgressIndicator());
        }
        final jogo = snapshot.data!;
        return JogoDetalhes(
          titulo: jogo.titulo,
          imagemPrincipal: jogo.imagemPrincipal,
          sinopse: jogo.sinopse,
          info: jogo.info.map((k, v) =>
              MapEntry(k, v is List ? v.join(", ") : v.toString())),
          imagensGaleria: jogo.imagensGaleria,
          links: jogo.links,
        );
      },
    );
  }
}

```

Antes, recebiam dados manualmente. Agora usam o FutureBuilder para:

- Carregar os dados do JSON via `carregarJogo(index)`.

- Esperar o carregamento assíncrono.

- Exibir `CircularProgressIndicator` enquanto carrega.

- Criar um `JogoDetalhes` já preenchido com os dados do JSON.

A vantagem é que qualquer alteração no arquivo JSON se reflete automaticamente nas páginas, sem precisar mexer no código.