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
