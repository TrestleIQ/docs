# Usage API — cURL Example

**Endpoint:** `GET https://platform.trestleiq.com/1.0/get_key_details`

Note: the Usage API is served from `https://platform.trestleiq.com`, not `https://api.trestleiq.com`.

## Key details and usage for a date range

```bash
curl --request GET \
  --url "https://platform.trestleiq.com/1.0/get_key_details?date_from=2026-11-01&date_to=2026-11-30" \
  --header "x-api-key: YOUR_API_KEY" \
  --header "Accept: application/json"
```

## Key details only (no date range)

Returns `status`, `created_at`, `quota`, and `qps`, with an empty `usage` array and an `Invalid date range` warning.

```bash
curl --request GET \
  --url "https://platform.trestleiq.com/1.0/get_key_details" \
  --header "x-api-key: YOUR_API_KEY" \
  --header "Accept: application/json"
```

## See also

- OpenAPI spec: [`openapi/usage.openapi.yaml`](../../openapi/usage.openapi.yaml)
- Fixture: [`fixtures/usage/response.success.json`](../../fixtures/usage/response.success.json)
- Full docs: [`api-reference/usage-api.mdx`](../../api-reference/usage-api.mdx)
