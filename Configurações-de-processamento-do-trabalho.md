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

Se deve gerar dados intermediários para visualização e análise dos resultados parciais obtidos durante o processamento ou não. Valore `0` ou `1`. Os arquivos de _debug_ ficarão disponíveis em `data/runtime`. *O desempenho será gravemente afetado* quando este atributo estiver com valor `1`.

#### Atributo `Threshold`

Corte entre _pixel_ pretos e brancos. Pontos com tom de cinza abaixo do valor definido serão considerados preto.
Valor entre `0` e `255`.

## Configurações da Busca das âncoras

> A localização das âncoras é o primeiro passo para interpretar as regiões da imagem. A busca das âncoras é feita através da comparação de [imagens pré-definidas](https://github.com/ufrgs/tarsius/blob/master/tarsius/src/static/ancora1.jpg) com os objetos contidos na imagem. Os parâmetros abaixo configuram como a busca deve ser feita e as características do objeto procurado.


Se você não sabe o significado de âncora nesse contexto, entenda primeiro como funciona o [Processo de interpretação de uma imagem](https://github.com/ufrgs/tarsius/wiki/Processo-de-interpretação-de-uma-imagem).

### Configuração da busca
#### Atributo `Search Area`

Quantidade de 'escalas' para a definir o primeiro tamanho da área de busca. Por exemplo, com uma resolução de 300dpi são aproximadamente 11.81 pixel por milímetro, com `Search Area`igual 10 a primeira área de busca seria um quadrado de 10*11.81 pixel de lado. 

#### Atributo `Quantidade máxima de expansões`

Enquanto um objeto de âncora não for encontrado a região de busca irá expandir (de acordo com `Taxa de expansão`) algumas vezes, nunca ultrapassando o limite definidor pela `Quantidade máxima de expansões`

#### Atributo `Taxa de expansão`

O quanto a região deve aumentar a cada expansão. Por exemplo, tendo uma área inicial de busca igual a 100 pixel e a taxa de expansão igual a 0.5, após a primeira iteração a área de busca será expandida para um quadrado de lado 150, após segunda interação para 225, etc. Aumentando a busca em 50% a cada iteração. 


### Configuração características das âncoras

#### Atributo `Área entre`

Área mínima e máxima para considerar o objeto durante carregamento e busca das âncoras. Após encontrar a primeira âncora esse valores serão alterados, será usado como referência a área do objeto encontrado e a tolerância definida em `Tolerância área`

#### Atributo `Tolerância área`

Tolerância na busca das âncoras, usado após a primeira âncora ser encontrada. Por exemplo, caso a área da âncora encontrada seja de 1000 pixel e `Tolerância área` seja 0.4 o valor de área mínima e máxima serão, respectivamente, 600 _pixel_ e 1400 _pixel_. 

#### Atributo `Igualdade mínima entre objetos`

Porcentagem mínima de igualdade na comparação de dois objetos. 

## Configuração da interpretação das regiões do template

#### Atributo `Taxa de preenchimento mínimo para elipses`
	
Taxa de preenchimento mínimo para considerar uma elipse preenchida. 

#### Atributo `Tolerância na validação do template`
	
Quantidade de diferenças aceitas na comparação da região usada para validação template. Usado somente se o campo `validaReconhecimento` foi definido no template. Considera como diferença enter a maior _string_ (definida em `validaReconhecimento` ou a interpretada durante o processamento) e a [maior subsequência](https://en.wikipedia.org/wiki/Longest_common_subsequence_problem) da segunda _string_.

#### Atributo `Referência dinâmica nos pontos`

Cada região de elipse do _template_ é referenciada pelas quatros âncoras. Caso não seja aplicado todos os pontos terão o mesmo 'peso' na hora definir o ponto real (único). Com o uso de `Referência dinâmica nos pontos` quanto mais próximo da âncora de referência o ponto estiver maior será o seu 'peso' ao definir o ponto real. Essa característica não causa efeito no resultado do processamento quando as imagens processadas não sofreram nenhum tipo de transformação 3D. Caso essas transformações estejam contidas nas imagem, recomenda-se o uso `Referência dinâmica nos pontos` que irá corrigir pequenas alterações 3D presentes na imagem.




