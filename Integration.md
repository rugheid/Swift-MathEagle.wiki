The Integration class currently support single variable function integration. Several methods are implemented, but the general integrate function still has to be written.

# Constants
Two constants define the basic behaviour of the Integration class:
- `INTEGRATION_ACCURACY` : defines the allowed error on the integration, standard is 10^-7
- `INTEGRATION_MAX_TIME` : defines the allowed time for the integration, standard set on 10 seconds
Both constants can be altered, so that the values don't have to be passed to every function call.