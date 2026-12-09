traefik_apps
============

Renders Traefik's dynamic configuration (file provider) for the apps published
through it: one route file per app, plus shared middlewares. Apps are listed
in `edge_apps` in each `*_servers` group's group_vars, and every Traefik that
runs this role renders the apps of all groups, or only those in
`traefik_apps_namespaces`.

Edge apps
---------

    edge_apps:
      - name: nodered            # unique within its namespace
        namespace: homelab       # or namespaces: [homelab, lab]
        fqdn: nodered.example.invalid
        backend_url: "http://{{ server_bind_ip }}:{{ app_port_nodered }}"
        sso:                     # optional: put the app behind SSO
          groups: [homelab_admins]
        internal_only: false     # optional: only from traefik_internal_source_ranges
        middlewares: []          # optional: more Traefik middlewares
        redirect_http: true      # optional: HTTP to HTTPS redirect (default)
        streaming: false         # optional: flush responses every 100ms
        backend_tls_insecure: false  # optional: accept a self-signed https backend

Each app gets a router on the `https` entry point for its `fqdn`, a
redirecting router on `http`, and a load-balancer service for `backend_url`.
An app whose `backend_url` is `https://` with a self-signed certificate, such
as the UniFi Network Application, needs `backend_tls_insecure: true`: its
service gets its own servers transport that skips certificate verification,
and no other route is affected.
Route files are named `55-edge-route-<namespace>-<name>.yml` (no namespace
prefix for `traefik_apps_default_namespace`), and files for apps no longer
listed are removed. With `traefik_apps_namespaces` set, only files of those
namespaces are; without it, every route file in the directory is.

The apps come from the `edge_apps` of every group named `*_servers`, or only
from `traefik_edge_route_groups` when it is set, e.g. to keep a host's
Traefik to its own apps:

    traefik_edge_route_groups: [iot_servers]

Each group's `edge_apps` are read from its first host, and the routes are
worked out once per play, so every host in a group serves the same names.
With `traefik_edge_apps_per_host: true`, each host instead builds its routes
from its own `edge_apps` for the groups it belongs to (from the first host
for any other group), and every step runs per host. Use it where hosts of
one group serve different names, e.g. a second host with its own `fqdn` in
its `host_vars`.

Since ansible-core 2.19, another host's `edge_apps` are templated with that
host's inventory variables only, never role defaults. Every variable a
`backend_url` uses, such as an `app_port_*`, must be defined in the inventory.

Single sign-on
--------------

With `traefik_sso_forward_auth_url` set, the shared route file defines a
forward-auth middleware named `traefik_sso_middleware` (`sso`), and every app
with `sso` is routed through it. Set the URL for every host whose Traefik
renders an `sso` app; rendering one without it fails the play rather than
publishing the app unprotected. Authelia's endpoint is
`http://<host>:<port>/api/authz/forward-auth`.

The `authelia` role reads the same `edge_apps` and turns each `sso` entry into
an access rule, so an app's groups are set in one place. Other route sources,
such as the `traefik` role's dashboard labels, refer to the middleware as
`sso@file`.

The middleware passes `traefik_sso_auth_response_headers` (`Remote-User`,
`Remote-Groups`, `Remote-Email`, `Remote-Name`) on to the app.

SSO protects the host name only. An app with no login of its own should be
published on loopback, with a `backend_url` that names its container on the
Docker network Traefik shares with it (`http://nodered:1880`), so that its
port doesn't skip SSO. Such a route only works on a Traefik on the same host.

Internal-only apps
------------------

An app with `internal_only: true` answers only requests from
`traefik_internal_source_ranges`; anyone else gets a 403, before SSO. Use it
for admin UIs on a Traefik that faces the internet:

    traefik_internal_source_ranges: [10.10.0.0/16]

Traefik checks the address the connection comes from, not `X-Forwarded-For`.
That is the client's own address behind a port forward, but would be the
proxy's behind Cloudflare's proxy or another reverse proxy, which would then
let everyone through. The `traefik` role's dashboard can use the same
middleware as `internal-only@file`.
