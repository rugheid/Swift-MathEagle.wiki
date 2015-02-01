The Integration class currently support single variable function integration. Several methods are implemented, but the general integrate function still has to be written.

# Constants
Two constants define the basic behaviour of the Integration class:
- `INTEGRATION_ACCURACY`: defines the allowed error on the integration, standard is 10^-7
- `INTEGRATION_MAX_TIME`: defines the allowed time for the integration, standard set on 10 seconds
Both constants can be altered, so that the values don't have to be passed to every function call.

# Methods

## midpoint(a: Double, _ b: Double, _ f: (Double) -> Double, error err: Double? = nil, k_max: Int = 100, maxTime t_m: Double? = nil) -> Double
Uses the simple iterative midpoint rule.

parameters:
- `a`: The beginpoint of the interval.
- `b`: The endpoint of the interval.
- `f`: The function
- `error`: The accuracy, standard set on `INTEGRATION_ACCURACY`.
- `k_max`: The maximum number of iterations, standard set on 100.
- `maxTime`: The maximum allowed time in seconds.