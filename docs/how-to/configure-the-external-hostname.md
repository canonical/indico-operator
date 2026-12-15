# How to configure the external hostname

The `site_url` configuration option sets the external URL for Indico. To expose
Indico through Gateway API, deploy `gateway-api-integrator` and connect it to
Indico through `ingress-configurator`. The Kubernetes cluster must have a
Gateway API controller installed.

```{warning}
This guide uses a self-signed certificate. Browsers and command-line clients
will not trust it by default. For production or public access, use a certificate
issued by a certificate authority trusted by your clients.
```

Assuming Indico is already running as `indico`, deploy the Gateway API
integrator, ingress configurator, and self-signed certificate provider:

```
juju deploy gateway-api-integrator --trust
juju deploy ingress-configurator
juju deploy self-signed-certificates
```

The `--trust` flag is required to let the Gateway API integrator create
Kubernetes Gateway resources.

Configure the Gateway API integrator to use the GatewayClass installed in your
cluster. Replace the placeholder with your GatewayClass name:

```
juju config gateway-api-integrator gateway-class=<your-gateway-class>
```

Connect the charms so that the Gateway API integrator provides HTTPS and the
ingress configurator routes requests from Indico:

```
juju integrate gateway-api-integrator self-signed-certificates
juju integrate gateway-api-integrator ingress-configurator
juju integrate indico ingress-configurator
```

HTTPS is enabled by default
(`enforce-https=true`); the certificate relation provides the TLS
certificate.

Set the same hostname on the ingress configurator and in Indico's `site_url`:

```
juju config ingress-configurator hostname=indico.local
juju config indico site_url=https://indico.local
```


The ingress configurator takes a bare hostname, while `site_url` must include
the URL scheme. Use `https://` for this HTTPS endpoint.

The hostnames must match. If they differ, the Gateway still forwards the
request to Indico, but Indico responds with a 404 "Invalid URL" page stating
that the instance can only be accessed via the URL configured in `site_url`.

Check that the applications are active and the ingress configurator is ready:

```
juju status
```

Find the Gateway IP address in the `gateway-api-integrator` status message
(`Gateway addresses: ...`). Use that address to send a request to Indico while
resolving `indico.local` to the Gateway:

```
curl -k --resolve indico.local:443:<gateway-ip-address> https://indico.local/
```

The response should include a redirect to Indico's bootstrap page, similar to:

```html
<!doctype html>
<html lang=en>
<title>Redirecting...</title>
<h1>Redirecting...</h1>
<p>You should be redirected automatically to the target URL: <a href="/bootstrap">/bootstrap</a>. If not, click the link.
```

The `-k` option skips certificate verification. Use it only to test this
self-signed certificate setup; do not use it to bypass certificate errors for
other endpoints.

For more details on the configuration options and their default values, see
the [configuration reference](https://charmhub.io/indico/configurations).