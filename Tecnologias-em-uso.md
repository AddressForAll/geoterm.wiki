Resumo das principais tecnologias utilizadas no GeoTerm, de certa forma justificando o não-uso de elefantes "caixa preta" como o [ElasticSearch](https://en.wikipedia.org/wiki/Elasticsearch) ou o [Apache Solr](https://en.wikipedia.org/wiki/Apache_Solr).

## Normalização textual
Nomes próprios bem controlados podem ter caixa alta e caixa baixa gerados automaticamente, distinguindo-se preposições e mesmo abreviações. O registro do termo portanto pode se limitar ao registro da *string* em sua forma mais simples, toda em caixa baixa e com apenas um espaço como separador nos termos compostos. A função `tlib.normalize()` executa essa normalização, preservando acentos. As formas canônicas são acentuadas, o não-acentuado é tratado como sinônimo.

## Text-search no PostgreSQL
As [tecnologias *Full Text Search*](https://www.postgresql.org/docs/current/textsearch.html) são implementadas através  dos tipos de dado [*tsvector* e  *tsquery*](https://www.postgresql.org/docs/current/datatype-textsearch.html).  Na tabela `tstore.term`  os termos são cacheados em `tsvector`.

## Metaphone localizado
O algoritmo _metaphone_ tem se mostrado eficiente para a indexação e agrupamento de palavras e termos semelhantes. Sua eficiência depende do grau de compromisso entre a grafia da palavra e sua expressão fonética, e portanto tem forte correlação cultural.  Na AddressForAll os projetos Brasil fazem uso do [metaphone-ptbr](https://github.com/AddressForAll/metaphone-ptbr). Outras línguas, como o espanhol, podem resgatar o [metaphone-standards](https://code.google.com/archive/p/metaphone-standards/).
