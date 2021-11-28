1. Configuration
    1. :m: Declarative configuration 
    2. :fire: Endpoint configuration inheritance
    3. :fire: Endpoint configuration overload
    4. :hourglass: Set of predefined configuration profiles aka presets (base on load profile)
    5. :m: Custom rules for URL declaration (simpler in compare to REGEXP for example: '/clusters/{cluster_id:i32}/comments/')
    6. :hourglass: Configuration groups (Common describing rules for multiple endpoints)
    7. :m: On-fly configuration changing (Based on some API without restarting)
    8. :m: Configuration validation
    9. :hourglass: Admin panel (Configuration editor (UI may bet based on API) and metrics)
    10. :m: Cache policy for all requests that didn't match on any Endpoint/Group configuration
    11. :hourglass: Priority of endpoint/group configurations
    12. :hourglass: Upstream balancing
    13. :hourglass: Configuration of invalidation relation between Endpoints
    14. :hourglass: Per application configuration (Based on HTTP host or Endpoints)
    15. :fire: Specification first (OpenAPI based configuration)
2. Backends
    1. :fire: In-memory
        1. :fire: Eviction policies
        2. :fire: Configurable size of in-memory storage
    2. :m: Distributed
    3. :hourglass: Persistent
3. Functionality
    1. :hourglass: Upstream balancing
    2. Locks
        1. :fire: Distributed locks
        2. :m: Instance local
    3. :m: Stale cache
    4. :fire: Cache invalidation based on Endpoints event. (Changing some data by another endpoint)
    5. :hourglass: Offload (Request storage with a re-sending request to upstream and cache invalidation based on response)
    6. :hourglass: TTL prediction algorithm
    7. :m: Metrics (Collector agnostic)
    8. :m: logs (tokio-tracing level debugging)
        1. :fire: opentelemetry
        2. :hourglass: tracing
    9. :hourglass: Rate limiting (bucket, sliding window, throttling, distributed) (research)
    10. :hourglass: Authorization support
    11. :hourglass: Cluster mode admin panel (k8s orchestration maybe)
    12. :hourglass: Inner OpenAPI
    13. :hourglass: On-load cache invalidation (Cache invalidation by application version or by OpenAPI changes)
    14. :fire: API based cache invalidation
4. Protocols
    1. :m: HTTP(S)
    2. :fire: gRPC
5. Documentation
    1. :fire: User guide with common use-cases (Described on configuration presets)
    2. :hourglass: Deployment examples
6. Cache key generation
    1. :m: Headers
    2. :m: Query params
    3. :m: Method
    4. :fire: Payload (Something like jq)
    5. :m: Path
7. Distribution
    1. :m: Docker
    2. :hourglass: Packages for all OS