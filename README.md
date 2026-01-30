📘 Kafka Consumer .NET Core Library

This is a reusable library to consume messages from Apache Kafka topics using .NET Core. It supports Avro, JSON, and Protobuf serialization formats using the Confluent Kafka client.

✨ Features

✅ Easy Kafka Consumer and Producer setup with minimal configuration

✅ Supports multiple message formats (Avro, JSON)

✅ Generic and type-safe deserialization

✅ Plug-and-play with Schema Registry

✅ Full logging support for observability

📦 Prerequisites
<ul>
  <li>.NET 6 or .NET Core 3.1+</li>
  <li>Apache Kafka setup (local or remote)</li>
  <li>Schema Registry (for Avro/JSON)</li>
  <li>Confluent.Kafka and Confluent.SchemaRegistry NuGet packages</li>
</ul>

❓ How to Setup Configuration of Producer, Consumer and Schema Registry?
<pre>
  <code>
    ProducerConfig producerConfig = new Confluent.Kafka.ProducerConfig
{
    BootstrapServers = "pkc-56d1g.eastus.azure.confluent.cloud:9092",
    SaslUsername = "FSG3CN7J56RMAHVP",
    SaslPassword = "YlmcV3JPCRcWD9VN/LGDhIvVpBUMSNPWz9i3McW05asdKi/JyA0i/gcBNd17IRrQ".Trim(),
    SecurityProtocol = Confluent.Kafka.SecurityProtocol.SaslSsl,
    SaslMechanism = Confluent.Kafka.SaslMechanism.Plain,
    Acks = Confluent.Kafka.Acks.All,
    ClientId = "ccloud-csharp-client-f236a985-d2b8-4430-8ee0-b0e97962360d\r\n",
    SocketTimeoutMs = 60000,
    RequestTimeoutMs = 30000
};

var config = new ConsumerConfig
{
    BootstrapServers = "pkc-56d1g.eastus.azure.confluent.cloud:9092",
    AutoOffsetReset = AutoOffsetReset.Earliest,
    EnableAutoCommit = true,
    SecurityProtocol = SecurityProtocol.SaslSsl,
    SaslMechanism = SaslMechanism.Plain,
    SaslUsername = "4ZPDN3PAAJFHQMSO",
    SaslPassword = "wzLd2b2Ji0rUxlh0/WVYa6QCGOIey5e6fLkZN4C/yGQ42VIgyAwdYUBWM/Jkf2ll".Trim(),
    GroupId = "ccloud-csharp-client-d1f9bffe-32a4-4d5d-9a04-b94489cc4f88"
};    

  </code>
</pre>

ℹ️ How to use schema registry client to the deserializer?
<pre>
  <code>
    var schemaConfig = new SchemaRegistryConfig
{
    Url = "https://pkc-56d1g.eastus.azure.confluent.cloud:443",
    BasicAuthCredentialsSource = AuthCredentialsSource.UserInfo,
    BasicAuthUserInfo = "FSG3CN7J56RMAHVP:YlmcV3JPCRcWD9VN/LGDhIvVpBUMSNPWz9i3McW05asdKi/JyA0i/gcBNd17IRrQ".Trim()
};
    var schemaregistry = new CachedSchemaRegistryClient(schemaConfig);
    //while passing to consumer method
var jsonserializer = new JsonDeserializer<MessageSchema>(schemaregistry).AsSyncOverAsync();
  //while passing to produce method when object is json 
  var jsonserializer = KafkaSerializer.GetJsonSerializer<MessageSchema>(schemaclient);
    //while passing to produce method when object is avro
    var avroserializer = KafkaSerializer.GetAvroSerializer<User>(schemaclient);
  </code>
</pre>

💡 Example to use main methods
<pre>
  <code>
    var result2 = await _kafkaProducer.ProduceMessage("UserNotificationAvro", user,
    avroserializer, producerConfig);
    List<MessageSchema> messages = await _kafkaConsumer.ConsumeMessageAsync<MessageSchema>("Topic_Testing", jsonserializer, config);
  </code>
</pre>
