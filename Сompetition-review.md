| Name                           | [traefik](https://doc.traefik.io/traefik-enterprise/middlewares/http-cache/) | [NGINX](https://nginx.org/ru/docs/http/ngx_http_proxy_module.html#proxy_cache) | [Varnish](https://varnish-cache.org/) | [sidecache](https://github.com/Trendyol/sidecache) | [krakend](https://www.krakend.io/docs/backends/caching/) | [envoy](https://www.envoyproxy.io/docs/envoy/latest/start/sandboxes/cache) [2] |
|--------------------------------|---------|-------|---------|-----------|---------|-------|
| Edition                        | Enterprise | Community [1] | Community [1] | Community | Community | Community |
| In-memory storage              | + | + | + | - | + | + |
| Distributed DB                 | - | + (with [module](https://www.nginx.com/resources/wiki/modules/redis/)) | - | Couchbase | - | - |
| Can be persistent              | - | + | + | + | - | - |
| Support                        | + | + | + | - | + | + |
| Сonfiguration complexity (0-5) | 1 | 3 | 4 | 1 | 2 | 1 |
| Dogpile effect prevention | ? | ? | ? | ? | ? | ? |
| Stale cache | ? | ? | ? | ? | ? | ? |

1. There is an enterprise version
2. "This extension is work-in-progress. Functionality is incomplete and it is not intended for production use." [source](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/cache/v3/cache.proto.html?highlight=cache)