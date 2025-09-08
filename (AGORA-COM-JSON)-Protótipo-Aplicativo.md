
# JSON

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


---

# carregarjson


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

---

# informjogos

```csharp

class Jogo {
  final String titulo;
  final String imagemPrincipal;
  final String sinopse;
  final Map<String, dynamic> info;
  final List<String> imagensGaleria;
  final Map<String, String> links; // <-- novo campo

  Jogo({
    required this.titulo,
    required this.imagemPrincipal,
    required this.sinopse,
    required this.info,
    required this.imagensGaleria,
    required this.links,
  });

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
}


```

---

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

---

# jogoscard (Sem alteração)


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

A classe JogoCard é um widget personalizado do tipo StatelessWidget, ou seja, é uma interface que não muda seu conteúdo durante a execução. Ela representa um card visual que exibe informações resumidas de um jogo, como a imagem, o título, uma descrição e a capacidade de navegar para outra tela ao ser clicado.

Ela recebe quatro parâmetros obrigatórios dentro do método _buildTituloDescricao(): titulo (que será exibido como o nome do jogo), imagem (caminho para a imagem do jogo nos assets), descrição (uma breve descrição do jogo) e rota (que define para qual rota o aplicativo deve navegar ao clicar no card.).

Visualmente, o JogoCard é construído como uma coluna vertical. Na parte de cima, há uma imagem exibida com tamanho fixo (largura 170 e altura 280). Logo abaixo, há uma área clicável criada com o widget InkWell (faz o nome do jogo ser "clicável"). Dentro dessa área há mais dois textos: o título do jogo com destaque (cor vermelha escura, tamanho grande e em negrito) e logo abaixo, a descrição centralizada.

Quando o usuário toca no card, o método Navigator.pushNamed(context, rota) é acionado, levando-o para a tela definida pela rota informada no parâmetro.

Esse widget foi criado para facilitar a reutilização do mesmo padrão de apresentação em vários lugares do aplicativo, especialmente na página inicial, onde vários jogos são listados.

---