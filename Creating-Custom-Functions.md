Here's a tutorial on creating custom functions with MQE.

To start, let's just make a simple `identity` function that takes in one argument, and returns it without doing anything.

```
package example

import "github.com/square/metrics/api"
import "github.com/square/metrics/function"

var Identity function.MetricFunction = function.MakeFunction(
    "identity",
    func(input api.SeriesList) api.SeriesList {
        return input
    },
)

func init() {
    registry.MustRegister(Identity)
}
```

That was easy! `function.MakeFunction` creates a `function.MetricFunction` for us by reflecting on the provided `func` argument. `registry.MustRegister` adds the function to the default global registry, and panics if there's a problem adding it (for example, if `identity` were already defined). MQE takes care of evaluating the argument and passing it in for us.

Let's try writing a `divide` function that takes in two scalars as arguments and divides them:

```
package example

import "github.com/square/metrics/api"
import "github.com/square/metrics/function"

var Divide function.MetricFunction = function.MakeFunction(
    "divide",
    func(numerator float64, denominator float64) (float64, error) {
        if denominator == 0 {
            return 0, fmt.Errorf("cannot divide %f by 0", numerator)
        }
        return numerator / denominator, nil
    },
)

func init() {
    registry.MustRegister(Divide)
}
```

As you can see, we can return evaluation errors as well. If the returned error isn't `nil`, MQE will stop evaluation and report it. Also, even though we didn't say anything, both of our arguments will be evaluated in parallel! This is especially useful for functions that have multiple arguments performing metric fetches.

Sometimes, we need a little bit of extra information to evaluate a function. For example, `transform.derivative` needs to know the resolution of the query in order to be able to scale the result appropriately.

If we ask for a `Timerange` we'll get what we want. Let's make a simple function that returns the query time as a string. We can use it to set a tag in the result.

```
package example

import "github.com/square/metrics/api"
import "github.com/square/metrics/function"

var Timestamp function.MetricFunction = function.MakeFunction(
    "timestamp",
    func(timerange api.Timerange) string {
        return fmt.Sprintf("%+v", timerange.End())
    },
)

func init() {
    registry.MustRegister(Timestamp)
}
```

Note that this function would be called like `timestamp()` in an MQE query; the `api.Timerange` is obtained from the MQE context, not as a formal parameter.