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

O atributo `id` assim como os atributos `casoTrue` e `casoFalse`, utilizados para conjuntos de elipses, podem ser uma _string_ ou uma função PHP que permita a definição de um identificador único para cada região dentro do conjunto. A assinatura da função será sempre a seguinte.

```php
function ($l, $b, $o) {
  return // algum identificador que seja único dentro do conjunto
}
```



