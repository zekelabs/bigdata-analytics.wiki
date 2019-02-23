1. Installation of docker
* sudo apt-get install docker-ce docker-ce-cli containerd.io

2. Cassandra using docker. This will setup cassandra in two nodes (required for write ops)
* sudo docker pull cassandra
* sudo docker run --name cassandra-doc1 -d cassandra:3.0
* sudo docker inspect cassandra-doc1 | grep IPAddress
* sudo docker exec -it cassandra-doc1 cqlsh 172.17.0.2
* sudo docker exec -it cassandra-doc1 nodetool status
* sudo docker run --name cassandra-doc3 -d -e CASSANDRA_SEEDS="$(sudo docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' cassandra-doc1)" cassandra:3.0

3. Install spark. This will be installed in local machine by simply downloading & untaring
* Java should be installed for pyspark to work

4. Install Kafka
* Download & untar.
* Run zookeeeper & kafka server



