## Dockerfile vs Image

### Using Dockerfile (Recommended)

* Full control of image
* Add dependencies
* Recommended for consistent environments

```bash
services:
  odoo:
    # image: iterativodo/dockerdoo:${ODOO_VERSION}
    build:
      context: .
      dockerfile: Dockerfile
    env_file: .env
```

### Using Prebuilt Image

Use when:
* Having internet restricted/limited
* Quick demo needed

```bash
services:
  odoo:
    image: iterativodo/dockerdoo:${ODOO_VERSION}
    # build:
    #   context: .
    #   dockerfile: Dockerfile
    env_file: .env
```

### Recommendation

Use Dockerfile unless in restricted environments or demos. Toggle in docker-compose.yml by commenting/uncommenting the relevant lines.


