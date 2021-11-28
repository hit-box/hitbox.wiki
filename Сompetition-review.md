| Name                           | [traefik](https://doc.traefik.io/traefik-enterprise/middlewares/http-cache/) | [NGINX](https://nginx.org/ru/docs/http/ngx_http_proxy_module.html#proxy_cache) | [Varnish](https://varnish-cache.org/) | [sidecache](https://github.com/Trendyol/sidecache) | [krakend](https://www.krakend.io/docs/backends/caching/) | [envoy](https://www.envoyproxy.io/docs/envoy/latest/start/sandboxes/cache) |
|--------------------------------|---------|-------|---------|-----------|---------|-------|
| Edition                        | Enterprise | Community [1] | Community [1] | Community | Community | Community |
| In-memory storage              | + | + | + | - | + | ? |
| Distributed DB                 | - | + (with [module](https://www.nginx.com/resources/wiki/modules/redis/)) | - | Couchbase | - | ? |
| Can be persistent              | - | + | + | + | - | ? |
| Support                        | + | + | + | - | + | + |
| Сonfiguration complexity (0-5) | 1 | 3 | 4 | 1 | 2 | 2 |

1. There is an enterprise version