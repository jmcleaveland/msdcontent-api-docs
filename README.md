# External Data API Documentation

Two files cover the MSD Content External Data API (Feature 20):

| File | Format | Audience |
|---|---|---|
| [`external-data-api.yaml`](external-data-api.yaml) | OpenAPI 3.0.3 | Import into Postman / Insomnia / Swagger UI |
| [`external-data-api-reference.md`](external-data-api-reference.md) | Markdown | Human-readable quick-reference for developers |

## Endpoint

```
GET {siteUrl}/wp-json/msd/v1/export/pages?key=YOUR_API_KEY
```

## Key Management

WordPress Admin → Settings → MSD Content → API Keys
