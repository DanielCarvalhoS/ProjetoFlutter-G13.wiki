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
Vamos usar o primeiro script para fazer o nosso mapeamento de rota.
De inicio importamos todas as outras páginas da nossa aplicação para assim fazermos a relação com o resto do nosso script. Além de importarmos o `flutter/material.dart`, que traz todos os widgets básicos pra usar no Flutter (como `Scaffold`, `MaterialApp`, `Text`, etc.)

`import 'package:dbc_2/paginainicial.dart';`

`import 'package:dbc_2/paginamadmax.dart';`

`import 'package:dbc_2/paginauncharted.dart';`

`import 'package:flutter/material.dart';`

------------

Logo após vamos utilizar o runApp para iniciarmos o nosso flutter e exibirmos o nosso aplicativo.

`runApp(const MyApp());`

Assim criamos a nossa classe MyApp que vai se tornar um `StatelessWidget`(Que é um Widget não possui estado mutável, ou seja, seu estado não pode ser alterado após a sua criação.) Afinal só queremos utilizar essa classe para organizar a ordem das nossa páginas. 
Ele configura o MaterialApp, que é o componente raiz do nosso código que vai especificar o `initialRoute:` '/': quer dizer que ele quer começar pelo caminho '/', nossa primeira página. 

`routes:` é um map que relaciona caminhos específicos a determinados widgets.
Isso quer dizer que cada rota é uma página específica, por exemplo: `'/segunda'` que é o nome da rota, um caminho que nós escolhemos pra acessar a janela `"PaginaMadmax()"`. 

`(_)` é o parâmetro que recebe o contexto, o BuildContext. Neste caso ele não é utilizado, por isso colocamos um underline pra dizer: "eu sei que ele existe, mas vou ignorá-la".

`()=> PaginaMadmax()` é uma função anônima que cria e retorna o widget PaginaMadmax.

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
--------

Começamos com um Widget diferente, esse sendo o `Scaffold`(é a estrutura visual básica que fornece uma estrutura para a implementação do Material Design em um aplicativo.), que está dentro do `materialApp`.
Logo após temos um Container cobre toda a largura da tela e também um `Padding`(É o espaçamento dentro do widget, entre o conteúdo e as bordas do próprio widget). Ele recebe uma cor de fundo vermelha que dentro ele possui um `Column` mostrando que recebe a orientação `crossAxisAlignment`(basicamente guia como as "Children" devem ser colocadas ao longo do eixo principal em um layout flexível):

o nome "DBC" (com fonte grande);

o título "INSPIRAÇÕES";
Que fica dentro de uma `SizedBox` que é básicamente é um espaço fixo na interface do usuário, que ali utilizamos para delimitar o espaço para o nosso título e posteriormente nosso parágrafo.

Indo adiante temos o `Expanded` faz o Container usar o espaço restante da tela. Dentro ele faz um `Row` que é um widget que organiza seus widgets filhos em uma linha horizontal. Junto do `mainAxisAlignment: MainAxisAlignment.spaceEvenly` que distribui o espaço uniformemente.

Assim utilizamos uma `Column` que exibe a imagem do jogo pegando os dados dela da pasta "assets" e o nome e descrições logo em seguida. Já a `InkWell` faz o nome do jogo ser "clicável", que pela ação do toque `onTap` ele vai executar o script fazendo a navegação de ir para a rota "/segunda" pelo `pushNamed`. 
Esse código é repetido na parte do Uncharted, que apenas alteramos as informações como nome, descrição e imagem.

# Terceiro&Quarto Script (PaginaMadmax e PaginaUncharted)