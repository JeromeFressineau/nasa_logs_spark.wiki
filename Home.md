Welcome to the nasa_logs_spark wiki!

questionário sobre spark:
_ Objetivo de cache em spark?
  - Armazenar dados em um lugar (RAM) mais rápido para leitura repetitiva

_ Codigo spark mais rápido que em MapReduce() ?
  - porque MapReduce escreve dados no HD e Spark usa o cache da memoria

_ que é SparkContext ?
  - é uma instancia do ambiente global do Spark

_ que é RDD ?
  - E uma abstração de um grupo de objeto heteróclito armazenados em diference lugar 
    para poder paralelizar operação

_ GroupByKey menos eficiente de reduceByKey():
  - Porque reduceByKey agrupa as chaves e depois reduce, para evitar mandar muito Key/Val
