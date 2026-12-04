# Usage API — Python Example

**Endpoint:** `GET https://platform.trestleiq.com/1.0/get_key_details`

## requests library

```python
import requests

headers = {
    "x-api-key": "YOUR_API_KEY",
    "Accept": "application/json",
}

response = requests.get(
    "https://platform.trestleiq.com/1.0/get_key_details",
    params={"date_from": "2026-11-01", "date_to": "2026-11-30"},
    headers=headers,
    timeout=30,
)
data = response.json()
if data["warnings"]:
    print("Warnings:", data["warnings"])
for row in data["usage"]:
    print(row["product_name"], row["query_count"])
```

## See also

- OpenAPI spec: [`openapi/usage.openapi.yaml`](../../openapi/usage.openapi.yaml)
- Fixture: [`fixtures/usage/response.success.json`](../../fixtures/usage/response.success.json)
- Full docs: [`api-reference/usage-api.mdx`](../../api-reference/usage-api.mdx)
