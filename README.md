# Nginx Lab Starter

This starter intentionally does **not** include an Nginx configuration file.
You will create the reverse-proxy configuration yourself as part of the lesson.

## Structure

```text
nginx-lab-starter/
├── app/
│   ├── app.py
│   └── requirements.txt
├── Dockerfile
├── compose.yaml
└── README.md
```

## Start the containers

```bash
docker compose up -d --build
docker compose ps
```

Nginx is published on host port 8080. At this stage it uses its stock default
configuration; it is **not yet** configured as a reverse proxy.

The Flask service is only exposed to other containers on the Compose network.
It listens on `0.0.0.0:5000` inside its container.

## Stop

```bash
docker compose down
```

## Next lesson task

You will create the Nginx configuration file and then add a bind mount to
`compose.yaml`. Do not add a configuration file until the lesson asks you to.
