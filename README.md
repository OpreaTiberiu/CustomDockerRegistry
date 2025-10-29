# Docker Registry + Cesanta Auth + Joxit UI Setup

## Overview

This setup **should run** a private Docker Registry with token-based authentication using Cesanta Docker Auth and a lightweight web interface from Joxit Docker Registry UI.

The issue I hit is that the UI can't use any authentication method so a different one should be used (but I did not find any)

## Services

* **Registry**: Docker image registry ([http://localhost:5000](http://localhost:5000))
* **Auth**: Cesanta Docker Auth service providing user authentication ([http://localhost:5001](http://localhost:5001))
* **UI**: Joxit Docker Registry Web UI ([http://localhost:8080](http://localhost:8080))

## Folder Structure

```
docker-registry-auth-ui/
├─ docker-compose.yml
├─ auth/
│   ├─ auth_config.yml
│   ├─ auth.key
│   ├─ auth.crt
```

## Usage

1. Generate self-signed certificates (if not already created):

   ```bash
   mkdir -p auth
   openssl genrsa -out auth/auth.key 2048
   openssl req -new -x509 -key auth/auth.key -out auth/auth.crt -days 365 -subj "/CN=Auth Service"
   ```
2. Generate the hashed passwords:

   ```bash
   docker run --rm httpd:2.4 htpasswd -nbB admin adminpass
   ```
3. Start the stack:

   ```bash
   docker compose up -d
   ```


# Portus + Docker Registry Setup

## Overview

This setup **should run** a private Docker Registry secured with Portus, which provides authentication, authorization, and a web UI. The code is found in `portus-compose.yml`.

I could not get Portus to work... The support for it is dead for ~6 years. I had to manually make the `/init` script used as an ENTRYPOINT executable inside the image and it still did not work.

PostgreSQL is used as the database backend for Portus.

## Services

* **Portus**: Web UI and authentication service ([http://localhost:3000](http://localhost:3000))
* **Registry**: Docker image registry ([http://localhost:5000](http://localhost:5000))
* **PostgreSQL**: Database for Portus (internal only)

## Folder Structure

```
docker-registry-portus/
├─ docker-compose.yml
├─ registry/
│   └─ data/
└─ portus/
    └─ db/
```

## Usage

1. Start the stack:

   ```bash
   docker compose up -d
   ```

## Notes

* Portus uses the PostgreSQL database for users and roles.
* Registry data is stored in `registry/data`.
* Default ports:

  * Portus: 3000
  * Registry: 5000
* Works best when Docker runs in WSL2/Linux container mode.
