# MVP
1. Configuration
    1. :m: Declarative configuration 
    5. :m: Custom rules for URL declaration (simpler in compare to REGEXP for example: '/clusters/{cluster_id:i32}/comments/')
    7. :m: On-fly configuration changing (Based on some API without restarting)
    8. :m: Configuration validation
    10. :m: Cache policy for all requests that didn't match on any Endpoint/Group configuration
2. Backends
    1. :m: Distributed
3. Functionality
    1. Locks
        1. :m: Instance locks
    2. :m: Stale cache
    7. :m: Metrics (Collector agnostic)
    8. :m: logs (tokio-tracing level debugging)
4. Protocols
    1. :m: HTTP(S) [issue](https://github.com/hit-box/hitbox/issues/25)
6. Cache key generation
    1. :m: Headers
    2. :m: Query params
    3. :m: Method
    5. :m: Path
7. Distribution
    1. :m: Docker

# Release 1.0
1. Configuration
    1. :m: Declarative configuration 
    2. :fire: Endpoint configuration inheritance
    3. :fire: Endpoint configuration overload
    5. :m: Custom rules for URL declaration (simpler in compare to REGEXP for example: '/clusters/{cluster_id:i32}/comments/')
    7. :m: On-fly configuration changing (Based on some API without restarting)
    8. :m: Configuration validation
    10. :m: Cache policy for all requests that didn't match on any Endpoint/Group configuration
    15. :fire: Specification first (OpenAPI based configuration)
2. Backends
    1. :fire: In-memory
        1. :fire: Eviction policies
        2. :fire: Configurable size of in-memory storage
    2. :m: Distributed
3. Functionality
    1. Locks
        1. :fire: Distributed locks
        2. :m: Instance local
    2. :m: Stale cache
    4. :fire: Cache invalidation based on Endpoints event. (Changing some data by another endpoint)
    7. :m: Metrics (Collector agnostic)
    8. :m: logs (tokio-tracing level debugging)
        1. :fire: opentelemetry
    14. :fire: API based cache invalidation
4. Protocols
    1. :m: HTTP(S)
    2. :fire: gRPC
5. Documentation
    1. :fire: User guide with common use-cases (Described on configuration presets)
6. Cache key generation
    1. :m: Headers
    2. :m: Query params
    3. :m: Method
    4. :fire: Payload (Something like jq)
    5. :m: Path
7. Distribution
    1. :m: Docker