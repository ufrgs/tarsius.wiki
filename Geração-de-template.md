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
Neste exemplo é definido o 'nome' do template e as regiões que ele possui. Para cada região alguns campos devem ser informados, acima uma região do tipo OCR numérico (tipo 1) é definida, junto com o seu identificador 'id' e o local onde se encontra na imagem (p1 e p2). Detalhes para configurar o gerador de _template_ podem ser encontradas em [Configuração gerador _template_](https://github.com/ufrgs/tarsius/wiki/Configura%C3%A7%C3%A3o-gerador-template)

## Usando linha de comando

Vamos simular a geração de um _template_ de nome `demo`. Sendo assim, primeiro é preciso criar um diretório em data/template de nome `demo`. 

> crie o diretório `data/template/demo`

Após e cole a imagem que servirá de base para geração do template. Esta imagem deve ter o nome `base.jpg` e possuir as regiões de interesse destacadas/preenchidas com pontos pretos (como na [imagem de exemplo](https://github.com/ufrgs/tarsius/blob/master/tarsius/tests/images/i1.jpg)).

> cole a imagem `base.jpg` no diretório `data/template/demo`

É preciso definir o arquivo gerador do _template_, sendo assim crie o arquivo `gerador.php` com a definição das regiões da imagem. (Informações sobre como definir o arquivo gerador em [Configuração gerador _template_](https://github.com/ufrgs/tarsius/wiki/Configura%C3%A7%C3%A3o-gerador-template))

> crie o arquivo `gerador.php` em `data/template/demo`

Com os arquivos `base.jpg` e `gerador.php` no diretório `data/template/demo` basta executar o gerador do _template_. As principais funções estão disponíveis para execução em linha de comando ou através da interface. As disponíveis para linha de comando estão listadas e explicadas em [Usando a linha de comando](wiki/Usando-linha-de-comando).

Estando na raiz da aplicação, execute:

> php web/protected/tarsius template --nome=demo

A mensagem `Template 'demo' gerado.` aparecerá se a execução finalizar com sucesso, e o diretório `data/template/demo` possuirá dois novos arquivos: `template.json` e `template.png`.

O primeiro é a versão final do _template_ com a definição de cada uma das regiões de interesse da imagem. (como o [arquivo de _template_ de exemplo](https://github.com/ufrgs/tarsius/blob/master/tarsius/tests/templates/template.json) mostrado acima).

O segundo é um _preview_ das regiões que foram interpretadas, contendo em cada uma das regiões o identificador que foi atribuído e um ponto desenhado no centro de massa.

## Através da _interface_ do sistema

Para **facilitar a criação do gerador do _template_** é possível utilizar a _interface_ de criação disponibilizada junto com a aplicação. Nela é os conjuntos de regiões são visualmente definidos e o arquivo gerador é criado.

Será considerado que a aplicação instalada está disponível através do endereço `http://localhost/tarsius`. 

- Acesse `http://localhost/tarsius`
- Clique na aba templates
- Clique em 'Novo template' no menu lateral
- Informe um nome para o template 
- Faça o _upload_ da imagem base para geração do template.

![imagem etapas upload imagem base](https://s3-us-west-2.amazonaws.com/tarsius/acesso-novo-template.gif)

Após fazer o _upload_ da imagem base para geração do template a interface de criação será mostrada. Nela é preciso selecionar as regiões da imagem que serão consideradas e informar suas características.

Neste exemplo somente a região com as elipses de respostas precisa ser selecionada. Após a seleção alguns parâmetros precisam ser especificados.

- Pressiona a tecle 'e' para informar que o tipo de região que será informada é um conjunto de elipses
- Clique primeiro na canto **inferior esquerdo** da região de interesse
- Mova o mouse até um segundo ponto de forma que a região de interesse forme um retângulo
- Informe a quantidade de colunas que os objetos formam
- Informe a forma que os objetos serão agrupados.
- Defina a área mínima (quantidade de ponto pretos) mínima e máxima para que um região seja considerado de  interesse.
- Informe o `identificador` para o conjunto de regiões
- Informe a `valor resultante` caso a elipse seja considerada preenchida
- Informe a `valor resultante` caso a elipse não seja considerada preenchida
- Clique em 'Gerar template' e aguarde.

![imagem etapas criação template](https://s3-us-west-2.amazonaws.com/tarsius/selecao-de-regiao.gif)

Detalhes sobre o significado dos campos descritos acima podem ser encontrados em [Configuração gerador _template_](https://github.com/ufrgs/tarsius/wiki/Configura%C3%A7%C3%A3o-gerador-template).

O _template_ recém criado estará disponível no diretório `data/template/demo` e conterá os arquivos `base.jpg`, `gerador.php`, `template.json` e `template.png`. Sendo, respectivamente, uma cópia da imagem de base utilizada para geração do template, o arquivo gerador criado a partir da tela criação, o arquivo final de _template_ que será usado para o processamento do trabalho e uma imagem de preview com as regiões que foram consideradas no _template_.

Alterações no _template_ podem ser feitas editando diretamente o arquivo `gerador.php`. Após cada alteração é preciso executá-lo novamente. Para tal, é possível usar a linha de comando como descrito no tópico anterior ou clicar em 'Aplicar edição' na lista de templates disponíveis.

Abaixo exemplo de como visualizar o resultado (imagem `template.png`) do _template_ recém criado, de com acessar a página de edição do arquivo gerador e de como aplicar as alterações realizadas. 

![imagem ver resultado](https://s3-us-west-2.amazonaws.com/tarsius/ver-resultado.gif)



 













