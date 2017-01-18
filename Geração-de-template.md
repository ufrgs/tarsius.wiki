## Visão geral

Considera-se _template_ o arquivo que contém as definições das regiões da imagem. O Tarsius utiliza o formato de arquivo [JSON](http://www.json.org/) para armazenar os _templates_. 

A imagem em [tarsius/tests/images/i1.jpg](https://github.com/ufrgs/tarsius/blob/master/tarsius/tests/images/i1.jpg) será usada como exemplo para geração do _template_ nos próximos tópicos.

O _template_ final utilizado para esta imagem pode ser encontrado em [tarsius/tests/templates/template.json](https://github.com/ufrgs/tarsius/blob/master/tarsius/tests/templates/template.json). Todos os valores são em milímetros.

Os campos obrigatórios para definição do _template_ são:

* ancora1: ponto central do primeiro triângulo usado como âncora.
* distAncHor: distância horizontal entre duas âncoras
* elpAltura: valor _default_ para a altura de uma elipse
* elpLargura: valor _default_ para a largura de uma elipse
* regioes: lista de regiões que devem ser interpretadas na imagem. Cada região deve conter o seu tipo e sua posição na imagem.

Os campos "refAncoras", "formatoSaida" e "validaReconhecimento" não são obrigatórios.

Os _templates_ devem ser armazenados em data/template/\<nome>, sendo \<nome> o identificador do _template_. (O diretório data/template é criado durante a instalação).

## Gerador de _template_

Como mostrado no arquivo de _template_ acima, cada uma das regiões da imagem teve o seu tipo e sua posição definida. Porém, somente a área de respostas do candidato possui 25 linhas e 20 colunas totalizando 500 regiões, definir manualmente de posição de cada uma delas é um trabalho penoso.

Para facilitar, é possível criar o _template_ utilizando um arquivo gerador. Nesse é possível definir uma parte da imagem que contenha 1 ou mais regiões e especificar o tipo e a saída para todas elas.

Uma especificação mínima para o arquivo gerador seria.
```php
<?php
return [
  'nome' => 'demo',
  'regioes' => [
    [
      'id'    => 'nro_template',
      'tipo'  => 1,
      'p1'    => [1325.5, 184],
      'p2'    => [1606.5, 278],
    ],
  ],
];
```
Neste exemplo é definido o 'nome' do template e as regiões que ele possui. Para cada região alguns campos devem ser informados, acima uma região do tipo OCR numérico (tipo 1) é definida, junto com o seu identificador 'id' e o local onde se encontra na imagem (p1 e p2). Detalhes para configurar o gerador de _template_ podem ser encontradas em [Configuração gerador _template_](wiki/gerador-template)

## Usando linha de comando

## Através da _interface_ do sistema