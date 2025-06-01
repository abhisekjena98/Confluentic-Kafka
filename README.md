Run Kafka in Docker : 

for extra information : https://github.com/confluentinc/cp-all-in-one/blob/7.7.0-post/cp-all-in-one/docker-compose.yml and https://docs.confluent.io/platform/current/get-started/platform-quickstart.html#ce-docker-quickstart


commands to execute : 
 - cd Confluentic-Kafka
 - docker-compose -f kafka-docker-compose.yml up

# Ports

To connect to services in Docker, refer to the following ports:

- ZooKeeper: 2181
- Kafka broker: 9092
- Kafka broker JMX: 9101
- Confluent Schema Registry: 8081
- Kafka Connect: 8083
- Confluent Control Center: 9021
- ksqlDB: 8088
- Confluent REST Proxy: 8082