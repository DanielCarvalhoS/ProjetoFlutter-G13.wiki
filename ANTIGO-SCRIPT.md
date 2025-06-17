# Primeiro Script (Main)

```csharp
import 'package:dbc_2/paginainicial.dart';
import 'package:dbc_2/paginamadmax.dart';
import 'package:dbc_2/paginauncharted.dart';
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
     initialRoute: '/',
     routes:{
      '/': (_) => PaginaInicial(),
      '/segunda': (_) => PaginaMadmax(),
      '/terceira':(_) => PaginaUncharted()
     }
   );
  }
}
```
------------
- Vamos usar o primeiro script para fazer o nosso mapeamento de rota.
De inicio importamos todas as outras páginas da nossa aplicação para assim fazermos a relação com o resto do nosso script. Além de importarmos o `flutter/material.dart`, que traz todos os widgets básicos pra usar no Flutter (como `Scaffold`, `MaterialApp`, `Text`, etc.)

`import 'package:dbc_2/paginainicial.dart';`

`import 'package:dbc_2/paginamadmax.dart';`

`import 'package:dbc_2/paginauncharted.dart';`

`import 'package:flutter/material.dart';`

------------

Logo após vamos utilizar o runApp para iniciarmos o nosso flutter e exibirmos o nosso aplicativo.

`runApp(const MyApp());`

- Assim criamos a nossa classe MyApp que vai se tornar um `StatelessWidget`(Que é um Widget não possui estado mutável, ou seja, seu estado não pode ser alterado após a sua criação.) Afinal só queremos utilizar essa classe para organizar a ordem das nossa páginas. 
Ele configura o MaterialApp, que é o componente raiz do nosso código que vai especificar o `initialRoute:` '/': quer dizer que ele quer começar pelo caminho '/', nossa primeira página. 

- `routes:` é um map que relaciona caminhos específicos a determinados widgets.
Isso quer dizer que cada rota é uma página específica, por exemplo: `'/segunda'` que é o nome da rota, um caminho que nós escolhemos pra acessar a janela `"PaginaMadmax()"`. 

- `(_)` é o parâmetro que recebe o contexto, o BuildContext. Neste caso ele não é utilizado, por isso colocamos um underline pra dizer: "eu sei que ele existe, mas vou ignorá-la".

- `()=> PaginaMadmax()` é uma função anônima que cria e retorna o widget PaginaMadmax.

------------


# Segundo Script (PaginaInicial)

```csharp

import 'package:flutter/material.dart';

class PaginaInicial extends StatelessWidget {
  const PaginaInicial({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
 body: Column(
  children: [
    Container(
      width: double.infinity,
      color: const Color.fromRGBO(178, 33, 33, 1),
      padding: EdgeInsets.all(16.0),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              Text('DBC',
                style: TextStyle(
                   color: Colors.white,
                   fontSize: 50,
                   fontFamily: "Buran USSR"),
              ),
            ],
          ),
          SizedBox(height: 20),
          Text('INSPIRAÇÕES',
              style: TextStyle(
                 color: Colors.white,
                 fontSize: 50,
                 fontWeight: FontWeight.bold)),
          SizedBox(height: 10),
          Text('Temos aqui exemplos clássicos de jogos incríveis na qual usaremos em um futuro projeto, nomeado DBC (Distribuidora, buscando criatividade). ',
              style: TextStyle(color: Colors.white, fontSize: 30)),
        ],
      ),
    ),
    
    Expanded( 
      child: Container(
        color: Colors.white,
        padding: EdgeInsets.all(16),
        child: Row(
          mainAxisAlignment: MainAxisAlignment.spaceEvenly,
          children: [
            Column(
              children: [
                SizedBox(
                   width: 200,
                   height: 280,
                   child: Image.asset('assets/Madmax.jpg'),
                 ),
                InkWell(
                  onTap: () {
                    Navigator.pushNamed(context, "/segunda");
                  },
            child: Column(
                children: [
                    Text('Mad Max',
                  style: TextStyle(color: Color.fromRGBO(178, 33, 33, 1), fontSize: 24, fontWeight: FontWeight.bold),
                ),
                    Text('Aventura Cinematográfica\nExploração\nAção',
                    textAlign: TextAlign.center,
                    )
                ]),
            )],
            ),
            Column(
              children: [
                SizedBox(
                   width: 200,
                   height: 280,
                   child: Image.asset('assets/Uncharted.jpg'), 
                 ),
                InkWell(
                  onTap: () {
                    Navigator.pushNamed(context, "/terceira");
                  },
            child: Column(
                children: [
                    Text('Uncharted',
                  style: TextStyle(color: Color.fromRGBO(178, 33, 33, 1), fontSize: 24, fontWeight: FontWeight.bold),
                ),
                    Text('Aventura Cinematográfica\nExploração\nAção',
                    textAlign: TextAlign.center,
                    )
                ],
            ),
                ),
              ]
            )
          ],
        )
      )
    )
  ],
 ),
)
);
}
}

```
------------

- Começamos com um Widget diferente, esse sendo o `Scaffold`(é a estrutura visual básica que fornece uma estrutura para a implementação do Material Design em um aplicativo.), que está dentro do `materialApp`.
Logo após temos um Container cobre toda a largura da tela e também um `Padding`(É o espaçamento dentro do widget, entre o conteúdo e as bordas do próprio widget). 
Ele recebe uma cor de fundo vermelha que dentro ele possui um `Column` mostrando que recebe a orientação `crossAxisAlignment`(basicamente guia como as "Children" devem ser colocadas ao longo do eixo principal em um layout flexível):


- o nome "DBC" (com fonte grande) e o título "INSPIRAÇÕES" este fica dentro de uma `SizedBox` que é básicamente é um espaço fixo na interface do usuário, que ali utilizamos para delimitar o espaço para o nosso título e posteriormente nosso parágrafo.


- Indo adiante temos o `Expanded` faz o Container usar o espaço restante da tela. Dentro ele faz um `Row` que é um widget que organiza seus widgets filhos em uma linha horizontal. Junto do `mainAxisAlignment: MainAxisAlignment.spaceEvenly` que distribui o espaço uniformemente.
Assim utilizamos uma `Column` que exibe a imagem do jogo pegando os dados dela da pasta "assets" e o nome e descrições logo em seguida. Já a `InkWell` faz o nome do jogo ser "clicável", que pela ação do toque `onTap` ele vai executar o script fazendo a navegação de ir para a rota "/segunda" pelo `pushNamed`. Esse código é repetido na parte do ****Uncharted****, que apenas alteramos as informações como nome, descrição e imagem.

------------

# Terceiro&Quarto Script (PaginaMadmax e PaginaUncharted)

```csharp
import 'package:flutter/material.dart';

class PaginaMadmax extends StatelessWidget{
  const PaginaMadmax({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            _construirTopo(context),
            const Text(
              'MAD MAX',
              style: TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
                color: Color.fromRGBO(178, 33, 33, 1),
              ),
            ),
            Image.asset( 'assets/Madmax.jpg',
              width: 200,
              height: 250,
            ),
            const SizedBox(height: 20),
            _construirInfos(),
            const SizedBox(height: 10),
            _construirSinopse(),
            const SizedBox(height: 10),
            _construirBotoes(),
            const SizedBox(height: 20 ),
            _construirGaleria(),
            const SizedBox(height: 20),
          ],
        ),
      ),
    );
  }

  Widget _construirTopo(BuildContext context) {
    return Container(
      color: const Color.fromRGBO(178, 33, 33, 1),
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
            onPressed: () => Navigator.pop(context),
          )
        ],
      ),
    );
  }

  Widget _construirInfos() {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 10),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children:[
          RichText(
            text: TextSpan(children: [
              TextSpan(text: "Direção/Produção: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Franke Rooke e John Fuller.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Empresa/Estúdio: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Avalanche Studios.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Gênero: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Ação-aventura.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Lançamento: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "10 de setembro de 2015\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Compositor: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Mats Lundgren.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Designer: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Magnus Nedfors.\n", style: TextStyle(color: Colors.black)),
              
              TextSpan(text: "Escritor: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Odd Ahlgren.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Programador: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Fredrik Lönn.\n", style: TextStyle(color: Colors.black)),
            ]),
          ),
        ],
      ),
    );
  }

  Widget _construirSinopse() {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(12),
      color: const Color.fromRGBO(178, 33, 33, 1),
      child: const Text(
        'SINOPSE:\n'
        'Torne-se Mad Max, um guerreiro solitário em um mundo selvagem pós-apocalíptico onde carros são a chave para a sobrevivência. Neste jogo de mundo aberto em terceira pessoa repleto de ação, você precisa lutar para sobreviver na Wasteland usando técnicas de combate a pé, ou no volante, contra gangues de bandidos ferozes.',
        style: TextStyle(color: Colors.white, fontSize: 15),
      ),
    );
  }

  Widget _construirBotoes() {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        _botao("TRAILER"),
        const SizedBox(width: 100),
        _botao("EMPRESA"),
      ],
    );
  }

  Widget _botao(String texto) {
    return ElevatedButton(
      onPressed: () {},
      child: Text(
        texto,
        style: const TextStyle(color: Colors.red, fontWeight: FontWeight.bold),
      ),
    );
  }

  Widget _construirGaleria() {
    final imagens = [
      'assets/MadmaxImg1.jpg',
      'assets/MadMaxImg2.jpg',
      'assets/MadMaxImg3.jpg',
      'assets/MadMaxImg4.jpg',
      'assets/MadMaxImg5.jpg',
    ];

    return SizedBox(
      height: 200,
      child: ListView.separated(
        scrollDirection: Axis.vertical,
        itemCount: imagens.length,
        itemBuilder: (context, index) => Image.asset(
          imagens[index],
          width: 150,
          fit: BoxFit.cover,
        ),
        separatorBuilder: (context, index) => const SizedBox(width: 8),
      ),
    );
  }
}


```

```csharp
import 'package:flutter/material.dart';

class PaginaUncharted extends StatelessWidget{
  const PaginaUncharted({super.key});
  
    @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SingleChildScrollView(
        child: Column(
          children: [
            _construirTopo(context),
            const Text(
              'UNCHARTED',
              style: TextStyle(
                fontSize: 25,
                fontWeight: FontWeight.bold,
                color: Color.fromRGBO(178, 33, 33, 1),
              ),
            ),
            Image.asset('assets/Uncharted.jpg',
              width: 200,
              height: 250,
            ),
            const SizedBox(height: 10),
            _construirInfos(),
            const SizedBox(height: 10),
            _construirSinopse(),
            const SizedBox(height: 10),
            _construirBotoes(),
            const SizedBox(height: 10),
            _construirGaleria(),
            const SizedBox(height: 20),
          ],
        ),
      ),
    );
  }

  Widget _construirTopo(BuildContext context) {
    return Container(
      color: const Color.fromRGBO(178, 33, 33, 1),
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
            onPressed: () => Navigator.pop(context),
          )
        ],
      ),
    );
  }

  Widget _construirInfos() {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 10),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children:[
          RichText(
            text: TextSpan(children: [
              TextSpan(text: "Direção/Produção: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Amy Hennig e Richard Lemarchand\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Empresa/Estúdio: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Naughty Dog.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Gênero: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Ação-aventura.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Lançamento: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "7 de dezembro de 2007\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Compositor: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Greg Edmonson.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Designers: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Richard Lemarchand, Hirokazu Yasuhara e Neil Druckmann.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Escritores: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Amy Hennig, Neil Druckmann e Josh Scherr.\n", style: TextStyle(color: Colors.black)),

              TextSpan(text: "Programadores: ", style: TextStyle(color: Colors.red)),
              TextSpan(text: "Pål-Kristian Engstad, Dan Liebgold e Travis McIntosh.\n", style: TextStyle(color: Colors.black)),
            ]),
          ),
        ],
      ),
    );
  }

  Widget _construirSinopse() {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(12),
      color: const Color.fromRGBO(178, 33, 33, 1),
      child: const Text(
        'SINOPSE:\n'
        'Depois de se aposentar como caçador de tesouros, Nathan Drake se vê obrigado a voltar ao mundo dos ladrões. Agora, o que está em jogo é algo muito mais pessoal. Nate embarca numa jornada pelo globo para desvendar uma conspiração histórica por trás de um famoso tesouro pirata. direção/produção: Neil Druckmann e Bruce Straley',
        style: TextStyle(color: Colors.white, fontSize: 15),
      ),
    );
  }

  Widget _construirBotoes() {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        _botao("TRAILER"),
        const SizedBox(width: 100),
        _botao("EMPRESA"),
      ],
    );
  }

  Widget _botao(String texto) {
    return ElevatedButton(
      onPressed: () {},
      child: Text(
        texto,
        style: const TextStyle(color: Colors.red, fontWeight: FontWeight.bold),
      ),
    );
  }

  Widget _construirGaleria() {
    final imagens = [
      'assets/NathanDrake.jpg',
      'assets/NathanDrake2.jpg',
      'assets/NathanDrake3.jpg',
      'assets/NathanDrake4.jpg',
      'assets/NathanDrake5.jpg',
    ];

    return SizedBox(
      height: 200,
      child: ListView.separated(
        scrollDirection: Axis.vertical,
        itemCount: imagens.length,
        itemBuilder: (context, index) => Image.asset(
          imagens[index],
          width: 200,
          fit: BoxFit.cover,
        ),
        separatorBuilder: (context, index) => const SizedBox(width: 8),
      ),
    );
  }
}

```
-------

- De inicio temos o mesmo código do script anterior, porém de diferente utilizamos o `Scaffold:` para ser o esqueleto básico da nossa nova página Flutter. Ele controla o body. `SingleChildScrollView:` faz a página rolar pra baixo, pra exibir todo o conteúdo. E dentro temos um `Column:` esse organiza tudo de forma vertical, um em cima do outro. _construirTopo(context) é um método privado que a classe fez pra deixar o código mais claro.

De adicional, temos um `SizedBox(height: 20):` ele serve pra dar espaçamento vertical entre determinados conteúdos.
Por exemplo: depois do topo, ele quer dar um espaço pra que o próximo widget não apareça "grudado" demais.

Já o `_construirInfos()`, `_construirSinopse()`, `_construirBotoes()`, `_construirGaleria():`
esses são métodos que você fez pra organizar o código, cada um construindo uma parte da UI. Isso evita que o build da sua PaginaMadmax fique gigante e confuso. Dessa forma o código fica mais claro, mais fácil de dar manutenção, e também de reaproveitar.


Após isso temos uma configuração similar ao script anterior (PaginaInicial) apenas modificando o tamanho da logo, fundo e adicionando um `IconButton` que faz o voltar, removendo a tela da stack pelo Navigator.pop, basicamente retornando a tela anterior. 


`_construirInfos():`
Temos o `RichText` e `TextSpan:` esses controlando o estilo de cada parte do texto. Uma parte vermelha pra o nome do item, e preta para o valor.


`_construirSinopse():`
Um Container que cobre toda a largura. Ele recebe um `padding` para dar espaço ao texto. Assim adicionando a cor de fundo vermelha e deixando texto branco.


`_construirBotoes():`
Faz um `Row` pra exibir dois botões, esses botões eram para ser os links que direcionam para o trailer do jogo e também a empresa, que será adicionado posteriormente.


`_botao():`
É um método de apoio, para minimizar a repetição de código. Ele faz um `ElevatedButton` com um estilo de texto personalizado. Por enquanto o onPressed não faz nada por enquanto.


`_construirGaleria():`
Ele faz um `ListView.separated` pra exibir várias imagens do jogo. `images` é um array de caminhos de imagens presentes no arquivo "assets". Ele exibe cada imagem com um `BoxFit.cover`(Isso garante que o container esteja completamente coberto pela imagem) Entre cada imagem ele joga um espaçamento de 8. A scrollDirection é vertical, fazendo que com o scroll do mouse seja possível analisar as outras imagens presentes, isso, verticalmente.

>[!Important]
>O outro script do Uncharted possui o mesmo código, mas novamente apenas alterando as informações presentes para ficar de acordo com o conteúdo do jogo.

