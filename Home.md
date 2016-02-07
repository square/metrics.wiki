### Introduction

Metrics Query Engine(MQE) provides SQL-like interface to time series data with powerful functions.

For example, to find which 10 endpoints have the highest HTTP latency on your web application farm:

```
select connection.http.latency
| aggregate.sum(group by endpoint)
| filter.highest_mean(10)
where application = 'httpd'
from -2hr to now
```
In MQE terminology `connection.http.latency` is the metric with tags `endpoint` and `application`.

### Infrastructure

MQE currently works best with Blueflood (based on cassandra) to store metric data. MQE provides an indexing system which is backed by Cassandra to automatically de-serialize dot-separated names.

MQE theoretically can work with any time series data store with support for tags. Please see demo folder for example implementation. Better documentation coming soon!

### Setup

This tutorial will help you set up MQE on a local machine, along with Cassandra and Blueflood instances.

###### Cassandra
  * wget http://archive.apache.org/dist/cassandra/2.0.16/apache-cassandra-2.0.16-bin.tar.gz
  * tar zxvf apache-cassandra-2.0.16-bin.tar.gz
  * cd apache-cassandra-2.0.16 && ./bin/cassandra # starts cassandra on port 7200 locally

More detailed instructions on http://wiki.apache.org/cassandra/GettingStarted

###### MQE
  * get go
  * go get -u -v github.com/square/metrics/...
  * ~/apache-cassandra-2.0.16/bin/cqlsh 127.0.0.1 -f ~/metrics/schema/schema.cql

###### Blueflood
  * git clone https://github.com/rackerlabs/blueflood.git
  * cd blueflood
  * mvn package -P all-modules # generates "uber" JAR with all dependencies
  * Setup blueflood.conf with query/ingestion only

```
cat >blueflood.conf <<BLUEFLOODCONF
# default cassandra
CASSANDRA_HOSTS=127.0.0.1:9160
DEFAULT_CASSANDRA_PORT=9160
ROLLUP_KEYSPACE=DATA
# http for ingestion/query
INGESTION_MODULES=com.rackspacecloud.blueflood.service.HttpIngestionService
QUERY_MODULES=com.rackspacecloud.blueflood.service.HttpQueryService
ZOOKEEPER_CLUSTER=NONE
# allow ingestions and queries
INGEST_MODE=TRUE
QUERY_MODE=TRUE
# no rollups yet
ROLLUP_MODE=FALSE
# ingest on port 1776
HTTP_INGESTION_PORT=1776
HTTP_INGESTION_HOST=localhost
# query on port 1777
HTTP_METRIC_DATA_QUERY_PORT=1777
HTTP_QUERY_HOST=localhost
BLUEFLOODCONF
```

  * Configure logging for blueflood

```
cat >blueflood-log4j.properties <<BLUEFLOODLOG
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %-20.20c{1}:%-3L - %m%n
log4j.logger.com.rackspacecloud.blueflood=DEBUG
log4j.logger.httpclient.wire.header=WARN
log4j.logger.httpclient.wire.content=WARN
log4j.logger.org.apache.http.client.protocol=INFO
log4j.logger.org.apache.http.wire=INFO
log4j.logger.org.apache.http.impl=INFO
log4j.logger.org.apache.http.headers=INFO
log4j.rootLogger=INFO, console
BLUEFLOODLOG
```
  * Setup blueflood schema in cassandra

```
~/apache-cassandra-2.0.16/bin/cqlsh 127.0.0.1 -f ./src/cassandra/cli/load.cdl
```

  * Start blueflood
```
/usr/bin/java -Dblueflood.config=file://$BLUEFLOOD/blueflood.conf -Dlog4j.configuration=file://$BLUEFLOOD/blueflood-log4j.properties -Xms1G -Xmx1G -classpath $BLUEFLOOD/./blueflood-all/target/blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar  com.rackspacecloud.blueflood.service.BluefloodServiceStarter
```

#### Metrics Conversion

MQE is designed to process Blueflood metrics as dot-separated names such as

* `webserver.host12.cpu.percent`
* `webserver.host13.http.login.200.count`
* `webserver.host17.http.login.404.latency.milliseconds`

MQE uses a series of user-specified conversion rules to transform these string-named metrics into tag-based ones. For example, the above metrics may be converted into

* `cpu.percent { app: webserver, host: 12 }
* `http.count { app: webserver, host: 13, page: login, response: 200 }`
* `http.latency.milliseconds { app: webserver, host: 17, page: login, response: 404 }`

There are example conversion rules in the directory `metrics/demo/conversion_rules` (TODO: merge https://github.com/square/metrics/pull/232)

### Cassandra Schema

You now have Cassandra running for the Blueflood instance. Next, you'll need to add the schema that MQE uses to store its metadata.

**WARNING**: In a production environment, Blueflood's Cassandra instance should be distinct from MQE's. For the sake of starting up quickly, this demo will have MQE and Blueflood share a Cassandra node.

To configure Cassandra for MQE, use the CQLSH (Cassandra Query Language Shell) interface. It can be found in `$CASSANDRA/bin/cqlsh`. Take the contents of [the MQE schema file](https://github.com/square/metrics/blob/master/schema/schema.cql) and paste them into CQLSH:

```
create keyspace metrics_indexer 
with replication = {
  'class':'SimpleStrategy', 'replication_factor': 3
};

use metrics_indexer;

create table metric_names (
  metric_key varchar,
  tag_set varchar,
  primary key ((metric_key), tag_set)
);

create table tag_index (
  tag_key varchar,
  tag_value varchar,
  metric_keys set<varchar>,
  primary key ((tag_key), tag_value)
);

create table metric_name_set (
  shard int,
  metric_names set<varchar>,
  primary key (shard)
);
```

This creates the `metrics_indexer` keyspace and adds tables for each type of the metadata that MQE stores.


#### Running an Indexer

The indexer is a system which takes emitted metrics and places them into the `metrics_indexer` table that MQE uses to perform queries. There are several ways that you can implement such an indexing service, but the basic principle is the same: it receives metric names, and stores them in the appropriate database.

MQE provides a sample indexer in `metrics/demo/ingest`. Launch the indexer with the appropriate arguments (referring to your running Blueflood and Cassandra instances). (Note: in a production system, it would be far better for Blueflood and MQE to have separate Cassandra instances).

#### Building Your Own Indexer

You'll probably want to develop your own indexer. In order to assist you, MQE provides an interface called `MetricMetadataAPI` which allows you to store and retrieve data from the MQE metadata store. An indexer is only interested in storing data. `MetricMetadataAPI` has two relevant methods:

```
// AddMetric adds the metric to the system.
AddMetric(metric TaggedMetric, context MetricMetadataAPIContext) error
// Bulk metrics addition
AddMetrics(metric []TaggedMetric, context MetricMetadataAPIContext) error
```

Ignoring `context` for now, you'll see that these methods require *tagged* metrics. Your metrics may look more like `app.host.metric.name.with.dots` which isn't in a tagged format. To assist with the conversion between untagged metric names and tagged metrics, MQE provides the `metrics/conversion_rule` package. Examples of conversion rules can be found in `demo/conversion_rules`.

These rules apply to the demo emission package, which leads us to:

### Emitting Metrics

MQE defers the storage of time-series data to Blueflood. For this reason, ultimately all published metrics go to two places:

* to Blueflood, where they are stored
* to the indexer (which only wants the name, not the value) and into the MQE metadata table

In `metrics/demo/emit`, you'll find a project which emits fake data (some simple random walks) for you to look at. It's designed to automatically send all datapoints to two places: the name and value to a blueflood instance, and then just the name to an indexer service (both over HTTP).

If you start up the emitter, then MQE's metadata will all be set up.

### Starting the UI

Once your Cassandra instance is ready, your Blueflood instance is launched and stores some metric data, and you have a source of metric data and something that indexes it for MQE, you're ready to start the UI.

`go run metrics/main/ui.go --config metrics/demo/example-config.yaml`

Then head to `http://localhost:1777` (specified in `example-config.yaml`) and you'll get the MQE UI.

Run a `describe all` query to get a list of all (3) tagged metric names.

* cpu.percentage
* connection.http.latency
* connection.http.count

Each of these metrics corresponds to dozens of time-series: one for each app, and for each host.

Run `describe connection.http.latency` to get a list of all the time-series associated with this metric name.

Now, run `select connection.http.latency from -30m to now`. You'll see a graph of these time-series for the past 30 minutes.