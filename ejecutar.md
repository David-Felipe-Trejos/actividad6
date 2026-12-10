# Comandos (PowerShell, dentro de la carpeta del proyecto)
docker compose up -d namenode datanode resourcemanager nodemanager kafka spark
docker exec namenode hdfs dfs -mkdir -p /datalake/raw/laboratorio /datalake/raw/lecturas
docker compose up -d simulador            # genera datos/laboratorio.csv y empieza a publicar en Kafka
docker exec namenode hdfs dfs -put -f /datos/laboratorio.csv /datalake/raw/laboratorio/
docker exec spark /opt/spark/bin/spark-submit --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.3 --conf spark.jars.ivy=/tmp/.ivy2 /app/streaming_alertas.py     # terminal 1 (deja corriendo)
docker exec namenode hdfs dfs -ls -R /datalake/raw/lecturas                     # terminal 2
docker exec spark /opt/spark/bin/spark-submit --conf spark.jars.ivy=/tmp/.ivy2 /app/batch_refinado.py
docker exec namenode hdfs dfs -ls /datalake/refinada /datalake/consumo
docker exec namenode hdfs fsck /datalake -files -blocks | more
# Web: http://localhost:9870 (HDFS)  http://localhost:8088 (YARN)
# Apagar: docker compose down -v
