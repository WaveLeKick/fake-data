[Fake Data](https://apify.com/vivid_astronaut/fake-data?fpr=data)

# Fake Data Generator API

Generate realistic fake data for testing. Names, emails, addresses, and more.

## Features

- **Fast Processing**: Lightning-fast fake data generator api powered by Azure
- **Reliable**: 99.9% uptime with automatic failover
- **Scalable**: Handle single requests or bulk operations
- **Secure**: Enterprise-grade security with API key authentication
- **Well Documented**: Comprehensive API documentation and examples

## Use Cases

- **Development**: Integrate into your development workflow
- **Automation**: Build automated pipelines
- **Integration**: Connect with other services

## Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | No | Type of fake data (name, email, address, phone, company) |
| `count` | integer | No | Number of items to generate |
| `locale` | string | No | Locale for generated data (e.g., en_US, pt_BR) |

## Output Format

```
{
  "success": true,
  "result": { ... },
  "timestamp": "2026-01-07T00:00:00Z"
}
```

## Code Examples

### JavaScript (Node.js)

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });

const input = {
  "type": "name",
  "count": 1,
  "locale": "en_US"
};

const run = await client.actor("vivid_astronaut/fake-data").call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")

run_input = {
  "type": "name",
  "count": 1,
  "locale": "en_US"
}

run = client.actor("vivid_astronaut/fake-data").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### cURL

```
curl -X POST "https://api.apify.com/v2/acts/vivid_astronaut~fake-data/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "type": "name",
  "count": 1,
  "locale": "en_US"
}'
```

## Pricing

**Model**: Pay per result
**Price**: $0.010 per result

You only pay for successful results. Platform usage costs are included.

## API Documentation

Full API documentation is available at:

- [Apify API Reference](https://docs.apify.com/api/v2)
- [Actor API Endpoints](https://docs.apify.com/api/v2#/reference/actors)

## Support

- **Issues**: Report bugs via Apify Console
- **Documentation**: [Apify Docs](https://docs.apify.com)
- **Community**: [Apify Discord](https://discord.gg/apify)

## Version History

See ./CHANGELOG.md for version history.

---

*Powered by Azure Cloud Infrastructure*