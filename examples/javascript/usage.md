# Usage API — JavaScript Example

**Endpoint:** `GET https://platform.trestleiq.com/1.0/get_key_details`

## Fetch API

```javascript
const response = await fetch(
  "https://platform.trestleiq.com/1.0/get_key_details?date_from=2026-11-01&date_to=2026-11-30",
  {
    headers: {
      "x-api-key": "YOUR_API_KEY",
      Accept: "application/json",
    },
  }
);
const data = await response.json();
if (data.warnings.length) console.warn(data.warnings);
console.log(data);
```

## Node.js (axios)

```javascript
import axios from "axios";

const { data } = await axios.get("https://platform.trestleiq.com/1.0/get_key_details", {
  params: { date_from: "2026-11-01", date_to: "2026-11-30" },
  headers: {
    "x-api-key": "YOUR_API_KEY",
    Accept: "application/json",
  },
});
console.log(data);
```

## See also

- OpenAPI spec: [`openapi/usage.openapi.yaml`](../../openapi/usage.openapi.yaml)
- Fixture: [`fixtures/usage/response.success.json`](../../fixtures/usage/response.success.json)
- Full docs: [`api-reference/usage-api.mdx`](../../api-reference/usage-api.mdx)
