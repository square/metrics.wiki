## Query Language

The Metrics Query Engine Language (MQEL) is described here by way of example. Examples will generally be accompanied by motivation for the corresponding functions or syntax.

## Basic Syntax

The language itself is specified in a [parsing expression grammar](https://en.wikipedia.org/wiki/Parsing_expression_grammar) in `metrics/query/language.peg`. PEG is an unambiguous grammar that can be parsed in guaranteed-linear time.

MQEL has several types of data:

* Numbers
* Durations
* Strings
* Series Lists

### Numbers

Numbers are signed values written in decimal notation (`15`, `-8`, `25.2`, `-16.00`). They may also be written in scientific notation (`1.3e5` or `7e-6`).

Anywhere that a series list is required, a number can be implicitly converted into a series list. The number will become a time series of constant value, having no tags.

### Durations

Durations are integers suffixed with a unit of time, and represent a measured duration of time. Examples: (`30s`, `5m`, `-10h`, `7hr`, `3d`, `2w`, `4M`, `4mo`, `2y`, `1yr`). These are all of the valid suffixes.

### Strings

Strings are enclosed in single or double quotes (`'foo'`, `"bar"`). Their contents are treated as verbatim, except that backslashes and backticks must be escaped by preceding them with a backslash (```"backslash: \\ backtick: \`"```). The enclosing quote character must also be escaped (`"A \"quote\" inside"`, `'the quote\'s escaped'`). You can escape the alternating quote character also, but this is not required (`"here \' the backslash is okay"`)

#### Timestamps

Strings sometimes represent timestamps. When this occurs, the following formats are permitted:

* 2006-1-2 15:04:05 MST
* 2006-1-2 15:04 MST
* 2006-1-2 15 MST
* 2006-1-2 MST
* 2006-1-2
* 2006-1
* 2006/1/2 15:04:05 MST
* 2006/1/2 15:04 MST
* 2006/1/2 15 MST
* 2006/1/2 MST
* 2006/1/2
* 2006/1
* Jan 2 2006 15:04:05 MST
* Jan 2 2006 15:04 MST
* Jan 2 2006 15 MST
* Jan 2 2006 MST
* Jan 2 2006
* Jan 2006
* 2 Jan 2006 15:04:05 MST
* 2 Jan 2006 15:04 MST
* 2 Jan 2006 15 MST
* 2 Jan 2006 MST
* 2 Jan 2006
* ANSI C: Mon Jan  2 15:04:05 2006
* Unix Date: Mon Jan  2 15:04:05 MST 2006
* Ruby Date: Mon Jan 02 15:04:05 +0000 2006
* RFC822: 02 Jan 06 15:04 MST
* RFC822Z: 02 Jan 06 15:04 +0000

If a value is omitted, it is treated as 0 (or 1, for the dates). When the timezone is omitted (or unknown), UTC is inferred. Keep in mind that the named timezones available depends on the computer running MQE.

### Series Lists

The "series list" type is fundamental to evaluating query in MQEL. A series list is a (generally) unordered list of time series, all with a common time range and resolution.

Each time series in the series list has a single point of data for each slot in the time range, depending on the time range's resolution. Typical resolutions are `30s`, `5m`, `20m`, `1hr`, `4hr`, and `1d`.

Each time series also has a collection of *tags*. These tags identify the series so that it can be recognized out of the collection of series in the series list. Tags are key-value pairs of strings.

Series lists are initially created by writing a metric name. For example, the metric `cpu.percent` will fetch all series whose name is "cpu.percent", and gather them into the series list. Inside this list, they're differentiated by their tags. For example, there may be an "application" tag that tells which application is being measured, and a "host" tag which tells what host is running the application.

Metric names generally consist of alphanumeric "segments" separated by dots. Letters, numbers, and underscores are all considered alphanumeric, but a segment cannot begin with a number, and the first segment cannot be an MQEL keyword.

If your metric names do not follow this pattern, then you can surround the metric name in backticks: ``` `metric-name.with.300.$@$unusual-%symbols` ```.

### Tagged Scalar Sets

A tagged scalar set holds a collection of scalars, each with an associated tagset. They're automatically convertible to a constant series list in the same way that a scalar value is convertible to a constant untagged series.

There's no way to write down tagged scalars in MQEL, but they can be created through functions like `summary.*`.

### Describe All

```
describe all
```

will list all metric names indexed by MQE. For information about a specific metric name in MQE, use the `describe [metric]` command.

### Describe [metric]

```
describe cpu.userspace.percent
```

will list all tag values associated with the metric called `cpu.userspace.percent`. It lists every tag key name that is associated with some metric having this name.

All associated values with be listed for each tag. Due to the potential for very large numbers of tagsets associated to a given metric, the `describe` command does not list complete tagsets, only the sets of values that each tag can take one.

For example, if there are the tagsets `{host: host14, app: database }, {host: host15, app: webserver}, {host: host15, app: database}, {host: host18, app: webserver}, {host: host19, app: webserver}` then performing `describe cpu.userspace.percent` will tell you:

|   Host  |
|---------|
| Host 14 |
| Host 15 |
| Host 18 |
| Host 19 |

|    App    |
|-----------|
| database  |
| webserver |

### Describe [metric] where [condition]

For metrics that have a lot of associated tagsets, finding the ones that you're looking for may be difficult. You can limit the tagsets that are returned by adding a `where` clause:

```
describe cpu.userspace.percent where app = 'database'
```

This query will only produce tag values associated to time series that have `app = 'database'`. For example, from the above example, you'll get

|   Host  |
|---------|
| Host 14 |
| Host 15 |

|   App    |
|----------|
| database |

Since only hosts 14 and 15 have time series where `app = 'database'`.

Or, for example, if you want to exclude a particular set of hosts, you could write

```
describe cpu.userspace.percent where not host in ('host14', 'host17')
```

### describe metrics where [tag] = [value]

In order to make it easier to discover metrics associated with a given application, environment, datacenter, service, host, etc., you can query metrics for having a particular tag value. For example,

```
describe metrics where app = 'webserver'
```

This query will list all metrics where at least one time series with that metric name has the tag `app` whose value is `webserver`.

Due to the difficulty of performing this reverse-lookup for large numbers of metric tagsets, compound conditions cannot be used in `describe metrics where ...`.

### select

The `select` query pulls timeseries from Blueflood and returns their values for a given timerange. The default MQE UI plots these timeseries in your browser using the Google Charts library.

MQE can also perform aggregations (sum, mean, min, max), transformations (moving average, derivatives, integrals, timeshifts, cumulative sums, ...), and filters (highest/lowest mean/min/max), with a few extra utility functions. It's also possible to define and use your own functions inside MQE. (TODO: add a tutorial on this).

An example of a simple `select` query:

```
select cpu.usage.percent
from -30m to now
```

All timeseries with the indexed metric name `cpu.usage.percent` will be fetched from Blueflood and presented, along with each of their timeseries.

The timerange is specified using `from` and `to`. It is mandatory to specify both of these. Legal constants are `now`, any negative integer followed by a time-unit suffix (`s`, `m`, `h`, `hr`, `d`, `mo`, `M`, `y`, `yr`), or a quote-enclosed date in one of various formats (TODO: specify these).

#### `where` clause

You can choose to select only timeseries with particular tag values by using the `where` clause:

```
select cpu.usage.percent
where app = 'webserver'
from -30m to now
```

The `where` clause can contain any arbitrary conditional (TODO: specify conditional syntax). It must go *before* the `from` and `to` specifiers.

The `select` keyword itself is optional, to make it easier to write brief queries. The following is equivalent to the above:

```
cpu.usage.percent
where app = 'webserver'
from -30m to now
```

#### Functions

MQE provides a large number of functions for transforming and inspecting your timeseries. The majority of these fall into the categories of aggregates, joins, transformations, and filters.

##### Aggregates

Aggregates take a collection of timeseries and combine them into a single timeseries. For example, if you have 10 hosts for an application, and each processes about 5-10 queries per second (QPS), it is useful to know the total number of queries that they are processing.

Suppose that the metric we're looking at is called `http.query.count`, which has the tags `app`, `host`,  and `page`. If we wanted to find the total QPS for our "webserver" app, then we can perform:

```
select aggregate.sum(http.query.count)
where app = 'webserver'
from -30m to now
```

However, this combines all of our pages' data together. We want to know the total QPS for each page, separately. So we use the `group by` modifier for aggregates:

```
select aggregate.sum(http.query.count group by page)
where app = 'webserver'
from -30m to now
```

The result will be a collection of timeseries, with one timeseries for each page, representing its total QPS across all hosts. We might be interested in doing the same for all of our pages, not just those in the webserver. So we can group by multiple tags:

```
select aggregate.sum(http.query.count group by page, app)
from -30m to now
```

Now there will be a single timeseries for each page in each app which represents the total QPS for all hosts. 

Since there are only 3 tags for this metric, this is actually the same as just grouping all timeseries which are the same, except for having different `host`s. For this reason, the `collapse by` modifier is allowed. We can represent the above query using

```
select aggregate.sum(http.query.count collapse by host)
from -30m to now
```

##### Joins

Suppose that you have a `cpu.percent` metric which lists the percentage of logical cores that an application is using, and you have a `cpu.limit` which is the maximum allowable usage for a given application.

Then if you want to know how much of the limit is being consumed, you can perform the query

```
select cpu.percent / cpu.limit * 100
from -30m to now
```

The arithmetic operators `+`, `-`, `*`, and `/` are defined so that they perform inner joins on the series list on which they operate.

To evaluate `A + B`, the cartesian product of `A` and `B` is computed. This consists of all pairs `(a, b)` where `a` is from `A` and `b` is from `B`.

Of these pairs, any pair where the left and right component disagree on a tag (for example, the left series has `app = 'webserver'` and the right has `app = 'database'`) are rejected. If one of the components has a tag that the other is missing, then there is no inconsistency.

All of the remaining pairs of series are combined by using the chosen operator, summing, subtracting, multiplying, or dividing corresponding entries in their values. If data is missing for either operand at a given point in time, the resulting value will also be missing.

Keep in mind that performing `A + B` can product anywhere between 0 and `|A| * |B|` resulting time series.

##### Transformations

Transformations operate separately on each time series in a series list. The simplest do things like computing derivatives or integrals.

```
select transform.rate( http.connection.count )
from -30m to now
```

This query will compute the queries-per-second for all HTTP pages. The function `transform.rate` automatically scales the result to the unit of `X per second` so you don't need to do manual scaling. In addition, `rate` is designed to work on increasing counters that reset periodically. If the data drops, `rate` won't show a negative value where the drop occurs.

If you want to detect drops, you can use `transform.derivative`. For example, to find how many connections are being added or removed for a given service, you could evaluate

```
select transform.derivative( rpc.active_connections )
from -30m to now
```

Some transformations can take extra parameters. For example, you can perform a moving average with a specified window, if your data is especially rough or noisy:

```
select transform.moving_average( cpu.percent, 5m )
from -3hr to now
```

The second parameter to `moving_average` is a duration. `moving_average` automatically extends the range of the request to fetch an extra `5m` of data so that it can accurately compute the moving average for even the early data in the query.

Imagine that you want to compare the data today to the data from last week. For this, you can use the `transform.timeshift` function.

```
select cpu.percent / transform.timeshift( cpu.percent, -1w ) * 100
from -1d to now
```

The result will be the percent increase over last week's CPU consumption.

##### Filters

Filters reduce the number of time series in a series list, to select only the ones that are important or interesting. For example, suppose that you wanted to find the top 5 most CPU-intensive hosts for Cassandra.

```
select filter.highest_mean(cpu.percent, 5)
where app = 'cassandra'
from -30m to now
```

The query will result in only the top 5 timeseries, sorted by their mean value in the queried interval. You can choose to select the `highest` or the `lowest`, or by the `mean`, `min`, or `max` of the interval.

Additionally, sometimes you'll want a bit of extra context for the results of the filter. For example, a recent spike might cause a host to climb to the #5 in CPU usage, but if you expand the window to see its behavior prior to this point, it drops down to #50, making it hard to observe its behavior.

For this, you can use the `filter.recent_highest_mean` function:

```
select filter.highest_mean(cpu.percent, 5, 1hr)
where app = 'cassandra'
from -4hr to now
```

The time series will be shown with data from the past 4 hours. However, when choosing which ones to filter out, only the most recent hour of data will be used. This allows you to get a little extra context on data that unexpectedly rises or drops.

##### Miscellanea

TODO

##### Pipes

To avoid large amounts of nesting in MQE expressions, "pipes" are provided as an alternate syntax to function calls.

Instead of writing `f(a, b, c)`, you can write `a | f(b, c)`. As a special case, `f(x)` can be written `x | f`.

You can chain pipes, so that `f(g(x))` is the same as `x | g | f`.

Functions that use `group by` can still be piped. For example, `aggregate.sum(cpu group by app)` can be written as `cpu | aggregate.sum(group by app)`.

Keep in mind that `x|f + y|g` will be parsed as `((x|f) + y)|g` which is the same as `g(f(x) + y)`, and **not** the same as `f(x) + g(y)`. The same behavior occurs with all other infix operators.

#### Sampling

When Blueflood performs rollups, it stores points as `average`, `max`, or `min`, which makes it easier to query rolled-up data. MQE lets you choose the "sampling method" for points using `sample by`:

```
select metric
from -30m to now sample by 'mean'
```

#### Conditions

We can restrict selects series based on tags by specifying a `where` clause, using any of the following *predicates*:

* `tag = 'value'`
* `tag != 'value'`
* `tag in ('a', 'b', 'c')
* `tag match 'regex'`
* `not P`
* `X and Y`
* `X or Y`

For example,

```
select cpu
where dc in ('east', 'west') and host != 'bad_host'
from -30m to now
```

Sometimes you want to apply filters to individual metrics instead of to the whole expression. To do this, use `metric[predicate]` syntax, such as

```
select cpu[dc='west'] / aggregate.mean(cpu)
from -30m to now
```

## Function Reference

### Aggregates

Aggregate functions can take a `group by ...` or a `collapse by ...` modifier. After using the tags (and the modifier, if present) to place the time series into groups, each group is condensed into a single time series.

#### `aggregate.sum(series)`

Corresponding points are summed into the resulting time series. Missing values are treated as 0.

If all data is missing then the result will be missing.

#### `aggregate.mean(series)`

Corresponding points in time are averaged into the resulting time series. Missing values are ignored. If all data is missing then the result will be missing.

#### `aggregate.min(series)`

Each point in the result is the minimum of all corresponding points in the metric in the group. Missing values are ignored. If all data is missing then the result will be missing. 

#### `aggregate.max(series)`

Each point in the result is the maximum of all corresponding points in the metric in the group. Missing values are ignored. If all data is missing then the result will be missing.

#### `aggregate.total(series)`

Counts the total number of series in the group. Therefore, this measure will be constant and strictly positive for the entire time range.

#### `aggregate.count(series)`

Counts the total number of non-missing values at this point in time. For example, if there are 10 series in the group, and at time `t` 2 of them are missing, then the result will be 8.

### Joins

Joins perform an inner join on the two operands (matching by tag sets) keeping only those joined pairs whose tags are consistent. The results are then pairwise combined using the associated operator.

#### `+`

Sums the time series. If either operand has a missing value, the result will also have a missing value.

#### `-`

Subtracts the time series. If either operand has a missing value, then the result will also have a missing value.

#### `*`

Multiplies the time series. If either operand has a missing value, then the result will also have a missing value.

#### `/`

Divides the time series. If either operand has a missing value, or the if the right operand is 0, then the result will also have a missing value.

### Transforms

Transforms change each time series independently. They sometimes take extra parameters to describe their behavior.

#### `transform.log(series)`

Each time series in the argument is transformed by the logarithm. Non-positive values are replaced with `NaN`, so they become missing. Missing values remain missing.

#### `transform.abs(series)`

Each time series in the argument is transformed by the absolute value. Missing values remain missing.

#### `transform.derivative(series)`

The series is transformed by its time-scaled derivative, in units of `values/second`. Missing values remain missing. The time range is expanded one point into the past in order to calculate a correct derivative for the first point in the series.

`y[n] = (x[n] - x[n-1]) / resolution`

#### `transform.rate(series)`

The `transform.rate` function is intended to be applied to series that represent non-decreasing counters. It computes a non-negative derivative.

if `x[n-1] < x[n]` then `y[n] = (x[n] - x[n-1]) / resolution`

otherwise `y[n] = (x[n] - x[0]) / resolution`

There's a special case to if `x[n] < x[n+1]` and `x[n] < x[n-1]` then `y[n] = 0`. This prevents erroneous upward spikes if it takes more than one slot for the count to drop to 0, due to downsampling.

#### `transform.integral(series)`

The series is substituted with its integral value, scaled to time (interpreting the input as having units of `x/second` produces a series with units of `x`).

The integral is taken from the start of the time range.

#### `transform.cumulative(series)`

This function computes the cumulative sum of the series. Generally, you want to use `transform.integral` instead, because `cumulative` depends heavily on the resolution of the data you're querying.

#### `transform.moving_average(series, duration)`

This function computes a moving average over the specified duration. It fetches extra data prior to the start of the timerange in order to get an accurate average for all values.

Missing data is ignored. If all data in a given interval is missing, then the resulting value is also missing.

#### `transform.timeshift(series, time)`

The function shifts the query forward or backward in time (depending on the sign of the second parameter).

#### `transform.lower_bound(series, lower_bound)`

This function places a lower bound on the values of the series. For example, `transform.lower_bound(series, 0)` will cause all values to be non-negative. Missing values are unchanged.

#### `transform.upper_bound(series, upper_bound)`

This function places a lower bound on the values of the series. For example, `transform.lower_bound(series, 100)` will cause all values to be at most 100. Missing values are unchanged.

#### `transform.bound(series, lower_bound, upper_bound)`

This function places a lower and upper bound on the values of the series. Missing values are unchanged.

#### `transform.nan_fill(series, scalar)`

This function replaces every missing value with the specified scalar.

#### `transform.nan_keep_last(series)`

This function causes every missing value to be replaced by the most recent not-missing value before it. Keep in mind that data which is missing in the initial part of your time range will not be filled in.

### Filters

Filters reduces the number of series in the result to `n`. They also sort the series in the order desired (if you filter for the lowest, the first will be the lower result; if you filter for the highest, the first will be the highest result). If there are fewer than `n` series, they will be sorted, but all will be returned unchanged.

If you specify a third argument, the filter considers only the most recent `time` interval of the time range when computing the value to sort each series. Essentially, the series will be sorted only based on their values within that interval. This allows you to gain additional context on the series without causing historical data to change which series are selected. Note that the interval can't meaningfully be larger than the selected time range.

#### `filter.lowest_max(series, n [,time])`
#### `filter.lowest_min(series, n [,time])`
#### `filter.lowest_mean(series, n [,time])`
#### `filter.highest_max(series, n [,time])`
#### `filter.highest_min(series, n [,time])`
#### `filter.highest_mean(series, n [,time])`

If you want to filter above or below specified thresholds, you can use these functions:

#### `filter.max_below(series, y [,time])`
#### `filter.min_below(series, y [,time])`
#### `filter.mean_below(series, y [,time])`
#### `filter.max_above(series, y [,time])`
#### `filter.min_above(series, y [,time])`
#### `filter.mean_above(series, y [,time])`

### Others

#### `tag.set(series, key, value)`

This adds a tag to the series, with the specified value. Series which already have the tag have their value updated.

#### `tag.drop(series, key)`

This removes a tag from the series. If the series does not have this tag, it is unchanged.


