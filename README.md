# Fusio API gateway

> **Decommissioned, 2026-12-08.** The `fusio` and `api-gateway` namespaces were
> deleted, the Fleet GitRepo that applied this chart was removed from
> `spainip/infra`, and `api.spainip.es` / `api-admin.spainip.es` no longer
> resolve to anything in the cluster.
>
> The two routes that mattered were both retired before the deletion:
> `/v1/overpass/interpreter` stopped working when the old Overpass instance was
> deleted on 2026-12-06, and `/v1/pota/*` moved to the map's own origin
> (`potamap.ea7klk.es/api/pota/*`) when this gateway went away.
>
> **Do not re-register this chart.** `fleet/api-gateway` still exists so the
> deployment can be read and, if ever needed, recreated deliberately — but the
> Fusio configuration (apps, credentials, routes) lived only in MySQL and is not
> in this repository. The data was dumped before deletion; a rebuild starts from
> that dump or from the admin UI, not from here.
>
> The chart's Grafana dashboard ConfigMap (`api-gateway-apisix-dashboard` in
> `cattle-monitoring-system`) was deleted too, and nothing recreates it.


Fleet-managed Fusio API management deployment for spainip.es.

- API and Fusio public service: https://api.spainip.es
- Fusio administration: https://api-admin.spainip.es/apps/fusio
- Mock API documentation: https://api.spainip.es/docs/

Secrets are created directly in the cluster and are not stored in this repository.
