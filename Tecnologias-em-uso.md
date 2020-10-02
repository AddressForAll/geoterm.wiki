
## Metaphone localizado
O algoritmo _metaphone_ tem se mostrado eficiente para a indexação e agrupamento de palavras e termos semelhantes. Sua eficiência depende do grau de compromisso entre a grafia da palavra e sua expressão fonética, e portanto tem forte correlação cultural.  Na AddressForAll os projetos Brasil fazem uso do [metaphone-ptbr](https://github.com/AddressForAll/metaphone-ptbr). Outras línguas, como o espanhol, podem resgatar o [metaphone-standards](https://code.google.com/archive/p/metaphone-standards/).

## Text-search no PostgreSQL
As [tecnologias *Full Text Search*](https://www.postgresql.org/docs/current/textsearch.html) são implementadas através  dos tipos de dado [*tsvector* e  *tsquery*](https://www.postgresql.org/docs/current/datatype-textsearch.html).  Na tabela `tstore.term`  os termos são cacheados em `tsvector`.
