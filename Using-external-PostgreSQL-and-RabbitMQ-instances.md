By using external instances of PostgreSQL and RabbitMQ multiple CSync instances can be used to handle higher workloads. 


##External PostgreSQL

To use an external PostreSQL instance, pass along the following environment variable when starting a CSync docker container.

    CSYNC_DB_STRING="jdbc:postgresql://[host]:[port]/[database]?user=[user]&password=[password]"

Check out the PostgreSQL [documentation](https://jdbc.postgresql.org/documentation/head/connect.html) for additional configuration options. 


##External RabbitMQ

To use an external RabbitMQ instance, pass along the following environment variable when starting a CSync docker container.

    CSYNC_RABBITMQ_URI="amqp://[user]:[password]@[host]:[port]/[virtualhost]"

Check out the RabbitMQ [documentation](https://www.rabbitmq.com/uri-spec.html) for additional configuration options.