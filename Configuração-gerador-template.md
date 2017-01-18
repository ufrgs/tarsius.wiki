## Visão geral

O gerador de template visa facilitar a criação de _templates_ permitindo a configuração de um conjunto de regiões.

#### Estrutura básica do gerador

O gerador deve ser no formato [PHP](http://php.net/). O arquivo é, basicamente, o retorno de um [array](http://php.net/manual/en/book.array.php) com as configurações gerais do _template_ e as características dos conjuntos de regiões da imagem.

```php
<?php
return [
  'nome' => 'demo',
  // Outros atributos irão aqui...
  'regioes' => [
    [
      // Configuração conjunto 1
    ],[
      // Configuração conjunto 2
    ],
  ],
];
```

As configurações dos conjuntos serão detalhadas no tópico 'Configuração dos conjuntos' abaixo. Os demais atributos gerais, além do `nome` serão explicados no final deste artigo no tópico 'Definição atributos gerais'.

#### Restrições
* as regiões dentro de um conjunto devem formar uma matriz `m` x `n`, sendo `m` e `n` valores inteiros quaisquer.

## Configuração dos conjuntos

#### Atributos obrigatórios

Os atributos `tipo`, `id`, `p1` e `p2` são obrigatórios para definir qualquer tipo de conjunto. Eles representam, respectivamente, o tipo, o identificador das regiões, o ponto **superior esquerdo** e o ponto **inferior direito** (formando um retângulo) do conjunto.


##### Atributo tipo

O atributo `tipo` pode conter o valores

* 0: conjunto de elipses
* 1: OCR numérico

```php
  'tipo' => 0, // ou 1
```

##### Atributo id

O atributo `id` assim como os atributos `casoTrue` e `casoFalse` (utilizados para conjuntos de elipses) podem ser uma _string_ ou uma função PHP que permita a definição de um identificador único para cada região dentro do conjunto. A assinatura da função será sempre a seguinte.

```php
  'id' => 'nome-unico',
// ou
  'id' => function ($l, $b, $o) {
    return $l . $b . $o; // ou qualquer outra combinação que gere um identificador único
  }
```

Quando o conjunto possui somente um região o `id` pode ser somente um string. Porém quando o conjunto especifica mais de uma região, por exemplo, o conjunto de elipses usados na folha de respostas, é preciso definir uma função que atribua um identificador único para cada uma das regiões do conjunto. Detalhes sobre o significado das variáveis `$b`, `$l` e `$o` estão abaixo no tópico 'Configuração conjunto de elipses'.




##### Atributo p1 e p2

Os atributos `p1` e `p2` devem possuir, cada um, o ponto 




