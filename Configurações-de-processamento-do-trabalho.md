## Visão geral

Durante a criação e configuração de um trabalho é possível associar um `perfil de configuração`. 

O perfil de configuração define características do processamento de imagem, como, por exemplo, o ponto de corte ([_threshold_](https://en.wikipedia.org/wiki/Thresholding_(image_processing))) para decidir entre _pixel_ brancos ou _pixel_ pretos, o valor _default_ para considerar uma elipse como preenchida ou não e outros.

## Perfil de configuração

Para criar um perfil clique no link 'Criar nova configuração' no formulário de criação. 

![Imagem link criação novo perfil de configuração](https://s3-us-west-2.amazonaws.com/tarsius/trab-add-perfil-config.png)

Quatro classes de configurações serão mostradas: `Básico`, `Geral`, `Busca das âncoras`  e `Interpretação das regiões do template`

## Configurações básicas

#### Atributo `Descrição`

Somente um nome a ser atribuído para o perfil, usado somente para facilitar a identificação de suas principais características.

## Configurações gerais
#### Atributo `Habilitar depuração`
#### Atributo `Threshold`

## Configurações da Busca das âncoras
### Configuração da busca
#### Atributo `Search Area`
#### Atributo `Quantidade máxima de expansões`
#### Atributo `Taxa de expansão`
### Configuração características das âncoras
#### Atributo `Área entre`
#### Atributo `Tolerância área`
#### Atributo `Igualdade mínima entre objetos`

## Configuração da interpretação das regiões do template
#### Atributo `Taxa de preenchimento mínimo para elipses`
#### Atributo `Tolerância na validação do template`
#### Atributo `Referência dinâmica nos pontos`



