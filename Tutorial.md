# Tutorial

This tutorial presents a walkthrough of MQE and its various features. For a more detailed information, look at the language and function reference.

# Describes

If we want to know all of the metrics that MQE knows about, we can say
```
describe all
```

and MQE will spit out all of the metrics that it knows about.

Maybe we're only interested in the ones that have to do with http. We can filter them with a regular expression by adding `match`:

```
describe all match "http"
```

and it will only return the metrics containing a substring matching the regular expression `http`. 

(Everywhere that double-quotes work in MQE, we can also use single-quotes)

Suppose we want to take a look at a metric that comes up, like `http.response_times.ms`. We can ask MQE to describe this metric in particular:

```
describe http.response_times.ms
```

We'll get back a list of columns; each column's name is the name of a tag associated with this metric, and each column will contain all of the tag's possible values. For example, we might get back

| host | datacenter | page   |
|------|------------|--------|
| hs14 | east       | login  |
| hs51 | north      | logout |
| hs78 | west       |        |
| hs98 |            |        |
| hs99 |            |        |

Keep in mind that not every combination of tags listed has to exist. Nor does every tag appear in exactly one series. For example, the actual tag sets might be

* (`hs14`, `east`, `login`)
* (`hs14`, `east`, `logout`)
* (`hs51`, `east`, `login`)
* (`hs51`, `east`, `logout`)
* (`hs78`, `north`, `login`)
* (`hs78`, `north`, `logout`)
* (`hs98`, `west`, `login`)
* (`hs98`, `west`, `logout`)
* (`hs99`, `west`, `login`)
* (`hs99`, `west`, `logout`)

We can restrict the tag sets that we get back by using **predicates**. For example, we might only be interested in series associated with the `west` DC:

```
describe http.response_times.ms
where datacenter = "west"
```

and we'll get back

| host | datacenter | page   |
|------|------------|--------|
| hs98 | west       | login  |
| hs99 |            | logout |

Note that even though we only included `datacenter` in our predicate, the other tag sets changed too! This is because (for example) host `hs14` only has a tag set where `datacenter = "east"`. The actual tag sets associated with this query are only:

* (`hs98`, `west`, `login`)
* (`hs98`, `west`, `logout`)
* (`hs99`, `west`, `login`)
* (`hs99`, `west`, `logout`)

The following also work and do pretty much what you might expect:

```
describe http.response_times.ms
where datacenter != "west"
```

```
describe http.response_times.ms
where host in ("hs78", "hs98", "hs99")
```

```
describe http.response_times.ms
where datacenter = "west" and page = "login"
```

```
describe http.response_times.ms
where datacenter = "west" or host = "hs78"
```

```
describe http.response_times.ms
where datacenter = "west" and not host = "hs99"
```

```
describe http.response_times.ms
where host match "hs9[0-9]*"
```

```
describe http.response_times.ms
where (host match "hs9[0-9]*" or dc = "north") and not host in ("hs99", "hs100")
```

But we probably want to actually see our data, and not just describe it. You can ask MQE to perform a query using `select`.

# Basic Selects

Let's just ask for all of the time series associated with the `http.response_times.ms`:

```
select http.response_times.ms
from -1d to now
```

MQE will present us a graph showing all of the time series associated with `http.response_times.ms`, with one line for each tag set.

We can choose the range of the query by changing the `from` and `to` rules. MQE understands various units for times (`ms`, `s`, `m`, `h` or `hr`, `d`, `w`, `M` or `mo` (28 days)). For example, the following also works:

```
select http.response_times.ms
from -2M to -1w
```

In addition, you can use timestamps in one of various formats, such as 

```
select http.response_times.ms
from 'Fri Jun 21 2016 16:31:15 GMT-0700'
to 'Fri Jun 24 2016 16:31:15 GMT-0700'
```

(if you omit a component of the timerange, in general it will default to 0; if you omit the timezone it will default to UTC)


Just like with `describe`, we can also filter the tag sets we get back using a `where` clause:
```
select http.response_times.ms
where datacenter = 'north'
from -30m to now
```
(note that the `where` clause must go before `from` and `to`)

In this case, we'll only get back lines whose `datacenter` tag is `north`. The available predicates are the same as in `describe`.

# Resolution and `resolution`

Usually, you won't have to specify the resolution of a query: MQE is good at figuring it out for you. If the time interval you're querying needs a certain resolution (because the full resolution data doesn't live along enough), then MQE can change the resolution for you.

In the occasional instances where MQE can't figure it out for you, you can specify the resolution yourself.

```
select http.response_times.ms
where datacenter = 'north'
from -30m to now
resolution 5m
```

The resolution will be at least as coarse as the resolution you specified. If you don't specify one, it implicitly defaults to `30s`.

If MQE ever complains that data doesn't live long enough at the requested resolution, try setting the resolution to be larger than the one you currently have.

# Sampling with `sample by`

When Blueflood performs rollups (taking high-resolution data and sampling it into low-resolution data for long-term storage), it computes a *min*, *mean*, and *max* for each point. By default, MQE with use the `mean` value for each point.

If you want to change this, use `sample by`:

```
select http.response_times.ms
where datacenter = 'north'
from -30m to now
sample by 'max'
```

This is especially useful for metrics like counters (where resets will appear incorrect when sampled by `mean`).

# Selects with Aggregate Functions

MQE provides a large library of functions that you can use to transform, aggregate, and filter your tag sets. Here's a quick walkthrough of some of them.

Let's go back to our HTTP example from before:

```
select http.response_times.ms
from -30m to now
```

MQE might give us back hundreds of time series, one for each page, and host, or any other data associated with each line. But we might just want a quick summary over time. `aggregate.mean` to the rescue!

```
select aggregate.mean(http.response_times.ms)
from -30m to now
```

The *function* `aggregate.mean` will take all of the series returned and combine them into one series by averaging the lines together.

We might want to see more information than just the overall mean. For example, how are we doing in each data center? We can answer this question using `group by`:

```
select aggregate.mean(http.response_times.ms group by datacenter)
from -30m to now
```

Now we'll get one line back per datacenter. Note that all other tags will be dropped. We can still use filters to exclude or filter on particular tags. For example

```
select aggregate.mean(http.response_times.ms group by datacenter)
where host != 'really_really_slow_host'
from -30m to now
```

The bad host will be excluded from the aggregate.

If we want to aggregate on multiple features, such as viewing each page's latency by datacenter, we can write

```
select aggregate.mean(http.response_times.ms group by datacenter, page)
where host != 'really_really_slow_host'
from -30m to now
```

Sometimes, there's a tag that we consider unimportant, and we just want to be able to combine lines together when they only differ by it. Let's say that we aren't really interested in division by `host`. Then we can use `collapse by` to write

```
select aggregate.mean(http.response_times.ms collapse by host)
from -30m to now
```

Besides `aggregate.mean`, there's also `aggregate.min`, `aggregate.max`, `aggregate.sum`, `aggregate.count`, and `aggregate.total`. Note that `count` will tell you how many points are present (i.e. not missing) at a point in time, while `total` will tell you how many lines there are (including ones missing points), so `total` will always be constant.

# Selects with Transformation Functions

Transformations can be used to make complex queries in MQE. A common example is wanting to see a rate of change.

For example, suppose we have a metric called `cpu.disk_usage`. We might be interested in how it changes over time. We can query

```
select transform.derivative(cpu.disk_usage)
from -1d to now
```

to see the numerical derivative of `cpu.disk_usage` over time. It will automatically be scaled to units of "X per second", regardless of the resolution the original query was made in (so you don't have to do anything!). For example, if `cpu.disk_usage` is measured in bytes, then the graph will be displayed in `bytes / second` (although MQE doesn't actually label any series with units).

A related transformation is frequently encountered when dealing with **counters**. A counter is a metric that monotonically increases before hitting some maximum value, where it resets. If we used derivative to track these, then we'd see massive negative spikes when the resets occur. To fix this, we'll use the function `transform.rate`, which only considers positive increases to have occurred.

```
select transform.rate(total.response.count)
from -1d to now
```

We can also do manipulations like smoothing data with a moving average:

```
select transform.moving_average(http.response_times.ms, 1h)
from -5d to now
```

MQE will automatically fetch extra data outside your timerange (in this case, `from -5d1h to now`) in order to ensure that the entire moving average is consistent.

# Selects with Joins (`+`, `-`, `*`, `/`)

Sometimes, you have two different series that you want to combine together. For example, you might want to divide the `total.response.time` metric by the `total.response.count` metric to get a "time-per-response" metric. MQE makes this really easy:

```
select total.response.time / total.response.count
from -1d to now
```

Behind the scenes, MQE perform a tag-based join on the metrics. Every line from `total.response.time` will be paired up with every line from `total.response.count`. Then, pairs of lines whose tags don't match will be discarded. The rest are combined together using the operation `/` point-wise.

Because of this, a line in one series may appear several times (or not at all!) in the result of the join. This can be useful, however. Consider this complex query:

```
select aggregate.mean(http.response_times.ms group by host) / aggregate.mean(http.response_times.ms group)
from -1d to now
```

We'll be able to see how each host's response times compare to the overall average at every point in time.

# Select with Filters

Sometimes, you'll have lots of lines in your graph, when you really only care about a few outliers. You can use `filter` functions to reduce the number of lines that MQE returns. For example,

```
select filter.highest_mean(10, http.response_times.ms)
from -1d to now
```

will look at all `http.response_times.ms` lines and sort them by their average value over the past day, then only give you the top 10 highest.

You can also filter by `min` or `max`, and take the `lowest` as well.

Sometimes, after performing one query, you'll want to get a little more context on the series that you've fetched, so you increase the interval that you're querying MQE with. But this can change the series that show up, because their mins, maxes, and means will change as older data is introduced!

To fix this, the `filter` functions take an optional third parameter which specifies how much of the interval to use for the fetch. For example, if I wanted to expand the above query to see these series over the past week, I can write

```
select filter.highest_mean(10, http.response_times.ms, 1d)
from -1w to now
```

# Syntax Sugar

MQE offers some syntax sugar to make it easier to deal with large queries. First, the `select` keyword is optional. So you can write

```
aggregate.mean(http.response_times.ms group by datacenter)
from -1d to now
```

and MQE will know you want to perform a query.

In addition, MQE has a *pipe syntax* for functions. Instead of writing `f(x, y)`, you can always write `x | f(y)`. For example,

```
http.response_times.ms
| aggregate.mean(group by datacenter)
from -1d to now
```

This becomes especially useful when you've got lots of operations in a row:

```
http.responses.count
| transform.rate
| aggregate.sum(group by datacenter)
from -1d to now
```

# Aliases

Sometimes, a complex subexpression can be given a name to make it easier to understand. You can think of these as labels for the data that will be presented (verbatim) in the UI after the series is rendered.

```
(http.responses.count | transform.rate) {HTTP QPS}
+
(rpcs.responses.count | transform.rate) {RPC QPS}
from -1d to now
```

# Examples

MQE provides a lot of functions, and you can combine them in a lot of ways. Here are a few that might be useful:

Week-over-week comparison:

```
http.response_times.ms / transform.timeshift(http.response_times.ms, -1w)
from -1w to now
```

# Function Reference

## Aggregates

These functions allow `group by` and `collapse by` to specify tags. They'll combine different series in the same expression based on the specified tags.

### `aggregate.max(series [group by tags])`

Max will return the maximum point at each point in time. Missing points will be ignored; if all points are missing at a given point in time, then the result will be missing too.

### `aggregate.mean(series [group by tags])`

Mean returns the mean of all present points at each time. Missing points are ignored; the mean will only include the others. If all points are missing at a given point in time, the result will be missing too.

### `aggregate.min(series [group by tags])`

Min will return the minimum point at each point in time. Missing points will be ignored; if all points are missing at a given point in time, then the result will be missing too.

### `aggregate.sum(series [group by tags])`

Mean returns the mean of all present points at each time. Missing points are ignored; the mean will only include the others. If all points are missing at a given point in time, **the result will be missing, not 0**.

### `aggregate.count(series [group by tags])`

Count tells how many points are present at each point in time.

### `aggregate.total(series [group by tags])`

Total tells how many **series** are present, even if their points are missing. Note that this means it's effectively constant. You can still use it with `group by` and `collapse by` to find the size of various subgroups, however.

## Transforms

Transforms generally operate on a per-line basis. They won't change the number of series returned or their associated tags.

### `transform.derivative(series)`

Derivative gives an instantaneous estimate for the derivative in the form `(y[i+1] - y[i]) / resolution (s)`, so you don't need to worry about your metric's scale or resolution: it will always be in `units/second`.

It's not appropriate for counters, because resets would look like massive negative spikes.

### `transform.rate(series)`

Rate acts just like derivative (including the scaling) except that it suppresses the negative spikes you'd see from counters.

### `transform.integral(series)`

Integral takes in a metric in units of `X/second` and produces a series in units of `X`, measuring the total amount from the start of the time range. It uses a simple Riemann integral over the time series. Missing points are treated as 0 in the input.

### `transform.cumulative(series)`

Cumulative takes in a metric and returns the cumulative sum of the metric. It **does not perform resolution-based scaling**. It is very uncommon that you want to use `cumulative`; generally use `integral` instead. Missing points are treated as 0 in the input.

### `transform.abs(series)`

Abs replaces each point with its absolute value. Missing points remain missing.

### `transform.log(series)`

Log replaces each point with its base-10 logarithm. Missing or non-positive input points will be missing in the result.

### `transform.bound(series, low, high)`

Bound will place limits on the values of `series`. If it goes above the scalar `high` or below the scalar `low`, then those points will be replace by their corresponding bounds. Missing points remain missing. If `high < low` then it will throw an error.

### `transform.lower_bound(series, low)`

Lower bound acts like bound, except with no upper limit.

### `transform.upper_bound(series, high)`

Upper bound acts like bound, except with no lower limit.

### `transform.nan_fill(series, default)`

`NaN` fill replaces all missing points with the specified default scalar.

### `transform.nan_keep_last(series)`

`NaN` keep last will replace each missing point with the most-recent non-missing point. If there is no such point in the current query window, the result will still be missing.

### `transform.moving_average(series, duration)`

Moving average will smooth the series with a moving average of the specified duration (for example, `series | transform.moving_average(1h)`. It automatically widens the underlying query interval in order to be able to smooth the earliest points as well.

Missing points are treated as missing (not 0) in the average; if all of the points in the smoothing interval are missing, the result point will be missing too.

### `transform.exponential_moving_average(series, duration)`

Exponential moving average will smooth the series with an exponential moving average with a halflife of the specified duration (for example, `series | transform.exponential_moving_average(1h)`. The query is widened by one half-life in order to be able to smooth the earliest queried points as well.

Missing points are treated as missing, but the weight of the average still decays over them (so the value will be easier to update as it crosses new points).

### `transform.timeshift(expression, offset)`

Timeshift will evaluate the expression as through it occurred at `offset` time relative to the queried interval. Positive values are future, while negative values are past.

## Tags

### `tag.set(series, tag, value)`

Set will assign the tag in the given series. If it's already present, it will be overwritten. If it's absent, it will be added. You can use this to influence the behavior of aggregates and joins. For example, `tag.set(cpu.percentage, "host", "server12")`.

### `tag.drop(series, tag)`

Drop will remove the tag from the given series. If it's not present, nothing will happen. You can use this to influence the behavior of aggregates and joins. For example, `tag.drop(cpu.percentage, "host")`.

### `tag.copy(series, target, source)`

Copy will copy the value of one tag to another. If the source is not present, the target will be deleted. You can use it to make different metrics more compatible, such as `cpu.user.percentage + tag.copy(box.cpu.percentage, "host", "box")`.

## Forecasts

Simple forecasting functions are available for analyzing your data.

### `forecast.drop(series, duration)`

Drop is helper functions you can use when building or evaluating forecasts. It erases all points in the most recent specified `duration`. 

### `forecast.linear(series [, extra_training_duration])`

Linear will replace each series with its least-squares linear regression. You can specify the `extra_training_duration` to ask it to request more points from earlier in its history.

### `forecast.rolling_seasonal(series, period, learning_rate [, extra_training_duration])`

If your data is approximately seasonal (i.e. cyclic) you can build an estimate for it with `rolling_seasonal`.

Each point in time is estimated using an exponential moving average of the corresponding point in the previous period. The learning rate lies between 0 and 1 and expresses how much weight to place on the current period when updating the rolling model.

You can specify that it should query additional data to build the model by adding the extra duration parameter.

### `forecast.rolling_multiplicative_holt_winters(series, period, level_learning_rate, trend_learning_rate, seasonal_learning_rate [, extra_training_duration])`

The multiplicative Holt-Winters model applies to data that is (approximately) of the form `(a + b*t)*s(t)` where `s` is a seasonal (cyclical) function of known `period`. Each of the parameters can be given its own learning rate (between 0 and 1) which specify the weight of each period over the previous in determining each of the values.

Additionally, you may optionally specify an extra parameter to fetch additional data in order to train the model better.

## Summarize

Summary functions take series and turn them into individual scalars. For example, you might be interested in the average of a series over the query period, or its minimum or maximum.

Summary functions replace *each* line with its summary *scalar*. The resulting scalars are *tagged* using the same tag sets as the original lines.

Tagged scalars can be used wherever a series is expected, and will expand into constants for their series. This is most useful when performing joins (`+`, `-`, `*`, `/`).

However, note that (at this time) joins on two tagged scalars will return a time series, and not a set of tagged scalars.

### `summarize.mean(series [, recent_interval])`

The mean of the series over the queried interval is returned. Missing points are ignored. If all points are missing, the result will be a `NaN` scalar value.

If provided, only the most `recent_interval` of points will be considered.

### `summarize.min(series [, recent_interval])`

The minimum of the series over the queried interval is returned. Missing points are ignored. If all points are missing, the result will be a `NaN` scalar value.

If provided, only the most `recent_interval` of points will be considered.

### `summarize.max(series [, recent_interval])`

The maximum of the series over the queried interval is returned. Missing points are ignored. If all points are missing, the result will be a `NaN` scalar value.

If provided, only the most `recent_interval` of points will be considered.

### `summarize.integral(series)`

The integral of the series over the queried interval is returned. Missing points are treated as 0. The units of the input are interpreted as `X/s` and the result is in units of `X`. Resolution-based scaling occurs automatically.

### `summarize.current(series)`

The current (last or most-recent) point is returned. If it's missing, the result scalar will be `NaN`.

### `summarize.oldest(series)`

The oldest (first or least-recent) point is returned. If it's missing, the result scalar will be `NaN`.

### `summarize.last_not_nan(series)`

The current (last or most-recent) non-missing point is returned. If all points are missing, the result scalar will be `NaN`.

### `summarize.first_not_nan(series)`

The oldest (first or least-recent) non-missing point is returned. If all points are missing, the result scalar will be `NaN`.
