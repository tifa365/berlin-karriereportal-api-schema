# Berlin Job Portal API

Unofficial API documentation for the Berlin administration job portal ([karriereportal-stellen.berlin.de](https://www.karriereportal-stellen.berlin.de)).

> **Note**: This is a reverse-engineered API. The official website is intended for browser use. Use responsibly and respect rate limits.

## Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/stellenangebote.html` | POST | Search job listings with filters |
| `/stellenangebote.html?yid={id}` | GET | Get job detail page |
| `/rss_generator-rss0.php` | GET | Get all jobs as Atom feed |
| `/jobsearch-jajax0.php` | GET | Autocomplete search |

## Documentation

See [openapi.yaml](openapi.yaml) for the full OpenAPI 3.0 specification including:

- Request/response schemas
- Filter parameters (agency, category, leadership position)
- Agency IDs (Bezirksämter, Senatsverwaltungen, etc.)
- Job category IDs
- Salary group references

## Example: RSS Feed

```bash
curl "https://www.karriereportal-stellen.berlin.de/rss_generator-rss0.php?unit=landberlin&lang=de"
```

## Example: Search Jobs

```bash
curl -X POST "https://www.karriereportal-stellen.berlin.de/stellenangebote.html" \
  -d "filter[volltext]=Ingenieur" \
  -d "filter[aufgabengebiet_id][]=61"
```

## License

This documentation is provided for educational purposes.
