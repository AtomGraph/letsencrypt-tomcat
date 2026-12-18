# letsencrypt-tomcat
Docker image combining Tomcat and LetsEncrypt HTTPS certificates

## Usage

     docker run \
        -v /etc/letsencrypt:/etc/letsencrypt \
        -e LETSENCRYPT_CERT_DIR=/etc/letsencrypt \
        -e PKCS12_PASSWORD=whateverest \
        -e JKS_KEY_PASSWORD=whateverest \
        -e JKS_STORE_PASSWORD=whateverest \
        atomgraph/letsencrypt-tomcat

## Configuration

Supported environment variables:
* `HTTP` - enable HTTP connector? (default: `true`)
* `HTTP_SCHEME`
* `HTTP_PORT`
* `HTTP_PROXY_NAME`
* `HTTP_PROXY_PORT`
* `HTTP_REDIRECT_PORT`
* `HTTP_CONNECTION_TIMEOUT`
* `HTTP_COMPRESSION`
* `HTTP_ENCODED_SOLIDUS_HANDLING` - what an encoded slash (`%2F`) in a request path does: `reject` (400), `decode` (to `/`) or `passthrough` (kept as `%2F`) (default: Tomcat's, `reject`)
* `HTTPS` - enable HTTPS connector? (default: `false`)
* `HTTPS_SCHEME`
* `HTTPS_PORT`
* `HTTPS_MAX_THREADS`
* `HTTPS_CLIENT_AUTH`
* `HTTPS_PROXY_NAME`
* `HTTPS_PROXY_PORT`
* `HTTPS_COMPRESSION`
* `HTTPS_ENCODED_SOLIDUS_HANDLING` - as `HTTP_ENCODED_SOLIDUS_HANDLING`, for the HTTPS connector
* `JKS_FILE`
* `JKS_KEY_PASSWORD`
* `KEY_ALIAS`
* `JKS_STORE_PASSWORD`
* `P12_FILE`
* `REMOTE_IP_VALVE` - enable `RemoteIpValve`? (default: `false`)
* `REMOTE_IP_VALVE_PROTOCOL_HEADER` - protocol header name (default: `X-Forwarded-Proto`)
* `REMOTE_IP_VALVE_PORT_HEADER` - port header name (default: `X-Forwarded-Port`)
* `REMOTE_IP_VALVE_REMOTE_IP_HEADER` - remote IP header name (default: `X-Forwarded-For`)
* `REMOTE_IP_VALVE_HOST_HEADER` - host header name (default: `X-Forwarded-Host`)

## More info

https://tomcat.apache.org/tomcat-9.0-doc/ssl-howto.html

https://certbot.eff.org/docs/
