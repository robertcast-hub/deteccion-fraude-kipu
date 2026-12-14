# Despliegue EFT: HTTPS por CloudFront

La red de Duoc (FortiGuard) bloquea sslip.io por la categoria "Dynamic DNS".
Por eso se pone una distribucion de Amazon CloudFront delante de la EC2.

Navegador --HTTPS--> CloudFront --HTTPS--> Caddy (EC2, 44-219-21-16.sslip.io) --> gateway

| Campo | Valor |
| --- | --- |
| Origin domain | 44-219-21-16.sslip.io (IP elastica 44.219.21.16) |
| Protocol | HTTPS only |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed HTTP methods | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE |
| Cache policy | CachingDisabled |
| Origin request policy | AllViewerExceptHostHeader |
| WAF | No |

El front llama a la API con rutas relativas (/api/...), asi que funciona por CloudFront sin cambios.

Comprobacion:
    curl -i https://<distribucion>.cloudfront.net/api/health
    curl -i -X POST https://<distribucion>.cloudfront.net/api/predict   # sin clave: 401
