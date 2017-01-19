## Visão geral

Considera-se trabalho a aplicação de um _template_ para um conjunto de imagens.

As informações mínimas que devem ser informadas para configurar um trabalho são:

* Nome do trabalho
* Diretório contendo as imagens quer serão processadas
* O _template_ que será utilizado
* Intervalo de tempo de distribuição

O intervalo de tempo de distribuição define de quantos em quantos segundos o diretório de imagens será consultado e novos arquivos serão distribuídos.

O campo não obrigatório 'URL das imagens' define um caminho HTTP onde as imagens do trabalho serão acessíveis pelo _browser_.

Além dessas configurações existem as configurações de processamento e as configurações de exportação que são explicadas, respectivamente, nas páginas [Configurações de processamento do trabalho](https://github.com/ufrgs/tarsius/wiki/Configurações-de-processamento-do-trabalho) e [Configurações de exportação do trabalho](https://github.com/ufrgs/tarsius/wiki/Configurações-de-exportação-do-trabalho)