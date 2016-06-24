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


