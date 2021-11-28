#MVP
1. Configuration
    1. :m: Declarative configuration 
    5. :m: Custom rules for URL declaration (simpler in compare to REGEXP for example: '/clusters/{cluster_id:i32}/comments/')
    7. :m: On-fly configuration changing (Based on some API without restarting)
    8. :m: Configuration validation
    10. :m: Cache policy for all requests that didn't match on any Endpoint/Group configuration
2. Backends
    2. :m: Distributed
3. Functionality
    2. Locks
        2. :m: Instance local
    3. :m: Stale cache
    7. :m: Metrics (Collector agnostic)
    8. :m: logs (tokio-tracing level debugging)
4. Protocols
    1. :m: HTTP(S)
6. Cache key generation
    1. :m: Headers
    2. :m: Query params
    3. :m: Method
    5. :m: Path
7. Distribution
    1. :m: Docker