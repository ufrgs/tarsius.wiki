![Logo](https://github.com/ufrgs/tarsius/blob/master/web/protected/webroot/img/logo-small.png)

Processamento de folhas óticas de respostas. 

Realiza a interpretação das marcas e caracteres de uma imagem a partir das informações contidas em um template(arquivo [JSON](http://www.json.org/)), o qual especifica a posição, o tipo e a saída esperada para cada região da imagem.

* [OMR](https://en.wikipedia.org/wiki/Optical_mark_recognition) de regiões elípticas
* [OCR](https://en.wikipedia.org/wiki/Optical_character_recognition) de caracteres numéricos
* Exportação dos resultados para base de dados ou via HTTP.
* Tolerância à transformações 2D (rotação, translação e escala) na imagem.
* Distribuição do processamento de um trabalho em vários núcleos


[Exemplo de folha óptica de respostas](https://github.com/ufrgs/tarsius/blob/master/tarsius/tests/images/i1.jpg)