Welcome to the Metrics Query Engine wiki!

# What's it for?

The Metrics Query Engine (MQE) provides a way for you to query metric information about the status and activity of your applications, servers, and hosts.

MQE is currently best-suited to working alongside [Blueflood](bluueflood.io) a metric service which stores timeseries data. Blueflood assigns each measurement a name, and stores associated metric data as a collection of (time, value) pairs. It also performs automated rollups on old data.

However, when there are a very large number of metrics to keep track of, since Blueflood stores its metric names simply as strings, there is no good way to discover or query them programmatically. Additionally, it functions exclusively as a timeseries data store, and does not provide an interface for performing complex queries.

MQE uses Blueflood to store metrics, while providing a means to query them by structured *tags* and to perform complex queries using a SQL-like language.

For example, to find which 10 pages have the highest HTTP latency on your webserver across all nodes, you can write a query like

```
select connection.http.latency
| aggregate.sum(group by page)
| filter.highest_mean(10)
where application = 'webserver'
from -2hr to now
```

Here we see the MQE metric name `connection.http.latency`, and refer to its tags `page` and `application`. For example, a corresponding metric name in Blueflood might be `webserver.box7.connection.http.login.latency` (where the `application` is `'webserver'`, the `host` is `'box7'`, and the `page` is `'login'`). MQE automatically keeps track of the Blueflood metric names associated with each MQE metric name, so they don't need to be mentioned in the queries.

The command

```
describe all
```

will list all MQE metric names, and if you find one you want to learn more about, you can perform

```
describe connection.http.latency
```

to get a description of all of the tags associated with the `connection.http.latency` MQE metric name.

# MQE Infrastructure

MQE uses Blueflood to store metric data. This means that in your infrastructure, you will need to send all of your metric information to Blueflood, differentiating metric information by their names. For this reason, it is best to use dot-separated terms corresponding to tag values. MQE provides a method of automatically converting Blueflood-style names into tagged MQE names, so that when new metrics start to appear, they will be available through MQE's queries almost right away.

In order to make searching metric possible, MQE stores metadata about metric names in a Cassandra cluster. (Cassandra is a NoSQL database that Blueflood uses internally to store metric data). However, in order to know what metrics exist, MQE needs to be told about them. Blueflood lacks an indexing system which is useful to MQE in order to update its metric data.

Therefore, MQE provides an indexing system which is backed by Cassandra. However, in order to be able to index metrics, it needs to know that they exist. For this reason, you'll need to set up a service which receives Blueflood's metric names so that they can be added into MQE. There is an example ingestion service over HTTP in `demo/ingest`. (TODO: merge the demo PR). MQE gradually clears out old metric names, so you'll need to re-ingest metrics periodically. 

The example fake-data emitter in `demo/emit` writes metric points to both Blueflood and the example MQE HTTP ingestion service.

# The MQE Setup Tutorial

This tutorial will help you set up MQE on a local machine, along with Cassandra and Blueflood instances. It also provides information on integration with [Square's inspect package for Go](github.com/square/inspect) (TODO) and a mock data source for testing the set up.

## Dependencies

MQE is written in Go. In order to use it, you'll have to [install Go](https://golang.org/doc/install). Once you've done that, run `go get github.com/square/metric` to get the MQE source. You'll also have to get its Go dependencies:

```
go get github.com/gocql/gocql
go get gopkg.in/yaml.v2
```

MQE depends on the following software:

* Cassandra
* Blueflood

MQE stores its metadata in Cassandra, and uses Blueflood as a backend for the timeseries data. Blueflood uses Cassandra to store its data under-the-hood. Because of this, in this tutorial, the Cassandra instance will be shared by the MQE application and the Blueflood application. *Note:* Don't do this in a production setting; MQE and Blueflood should have separate Cassandra instances.

### Setting up Cassandra

First you'll need to (get Cassandra](http://cassandra.apache.org/). As of time of writing, Cassandra is on version 2.1.9.

For setting up the demo, download the binaries to a development folder somewhere on your computer. I just put it in `~/apache-cassandra-2.1.9`. I'll refer to this directory as `$CASSANDRA` from here on.

You can start the Cassandra instance on the default port 9160 by running `$CASSANDRA/bin/cassandra`. This starts the Cassandra instance in a new process. *Note:* Stopping Cassandra seems to require looking for its processes and killing them manually. There doesn't seem to be a good way to automatically stop it.

Queries to Cassandra can be performed through the `$CASSANDRA/bin/cqlsh` command line interface. We'll come back to this once Blueflood and MQE are installed.

### Setting up Blueflood

[Blueflood](http://blueflood.io/) is a Java database for storing timeseries data. Internally, it's backed by Cassandra. It offers a few extra features, like automated rollups for older data and the ability to sample by mean, min, or max. As of time of writing, Blueflood is on version 2.0.0.

The Blueflood GitHub project has a [10 minute setup guide](https://github.com/rackerlabs/blueflood/wiki/10-Minute-Guide) which describes how to set it up. You'll need Maven and Cassandra to be installed to complete it.

*Note:* While running `mvn package -P all-modules`, a test failed. The test assumes that a map will be serialized in a particular order, which is no longer the case. The affected file was `/blueflood/blueflood-core/src/test/java/com/rackspacecloud/blueflood/io/serializers/IMetricSerializerTest.java`. The test itself can simply be corrected to reflect the correct (actual) output on your machine. (TODO: upstream patch) 

After following the 10-minute-guide, you'll have an "uber JAR" which contains Blueflood and all its dependencies. Put this JAR into a new directory. I'll refer to this directory as `$BLUEFLOOD` for the rest of this tutorial.

You'll have to create the following files in the `$BLUEFLOOD` directory:

* `blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar`: the uber JAR
* `blueflood.conf`: the configuration file (see below for example, mostly borrowed from the Blueflood 10 minute guide)
* `blueflood-log4j.properties` a log configuration file (see below for example, mostly borrowed from the Blueflood 10 minute guide)
* `start.sh` a shell file for launching the Blueflood JAR

An example `blueflood.conf` file:

```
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
```

*Ingestion* is where metrics data are sent to be recorded in the Blueflood database. *Query* is the HTTP host to contact to retrieve timeseries data from the database. Note that ingestion happens on port 1776 and querying happens on port 1777. (You can of course change these to whatever you want).

An example `blueflood-log4j.properties` file:
```
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p %-20.20c{1}:%-3L - %m%n
log4j.logger.com.rackspacecloud.blueflood=DEBUG # Change to DEBUG for more output from Blueflood
log4j.logger.httpclient.wire.header=WARN
log4j.logger.httpclient.wire.content=WARN
log4j.logger.org.apache.http.client.protocol=INFO
log4j.logger.org.apache.http.wire=INFO
log4j.logger.org.apache.http.impl=INFO
log4j.logger.org.apache.http.headers=INFO
log4j.rootLogger=INFO, console
```

And a start script for `start.sh`:

```
#!/bin/bash
/usr/bin/java \
	-Dblueflood.config=file://$BLUEFLOOD/blueflood.conf \
	-Dlog4j.configuration=file://$BLUEFLOOD/blueflood-log4j.properties \
	-Xms1G \
	-Xmx1G \
	-Dcom.sun.management.jmxremote.authenticate=false \
	-Dcom.sun.management.jmxremote.ssl=false \
	-Djava.rmi.server.hostname=localhost \
	-Dcom.sun.management.jmxremote.port=9180 \
	-classpath blueflood-all-2.0.0-SNAPSHOT-jar-with-dependencies.jar com.rackspacecloud.blueflood.service.BluefloodServiceStarter 2>&1
```

Note the reference to `$BLUEFLOOD` in the configuration. TODO: I'm not sure if environment variables will actually expand here.

Once you've started the server, go ahead and try to ingest and query some metrics as the 10-minute-guide suggests, to check that everything is working so far.

### Metrics Conversion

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


### Running an Indexer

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

