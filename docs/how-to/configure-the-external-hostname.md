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

Set the hostname on the ingress configurator and the corresponding HTTPS URL
on Indico:

```
juju config ingress-configurator hostname=indico.local
juju config indico site_url=https://indico.local
```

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