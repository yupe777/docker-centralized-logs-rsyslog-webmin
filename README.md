# Servidor Centralizado de Logs con rsyslog y Webmin (Docker Compose)

Arquitectura desacoplada en contenedores Docker para la recepción, centralización y auditoría web de registros (*logs*) en Linux, aplicando separación de responsabilidades y principio de mínimo privilegio mediante volúmenes de solo lectura (`:ro`).

## Arquitectura

```text
Cliente / Host Linux (logger UDP 5514)
        │
        ▼
[ servidor-logs | 172.30.0.10 ]  (rsyslogd -n · puerto 5514:514/udp)
        │  escritura (rw)
        ▼
   ./logs  ──▶  /var/log/remote/<host>/<programa>.log
        ▲
        │  solo lectura (:ro)
[ webmin-logs   | 172.30.0.20 ]  (Webmin HTTPS · puerto 10000:10000)

Red interna: logs-network (driver: bridge · subred 172.30.0.0/24)
```

## Características clave
- **Desacoplamiento de servicios:** el recolector `rsyslog` y la interfaz administrativa `Webmin` corren en contenedores separados.
- **Principio de mínimo privilegio:** `webmin-logs` monta `./logs:/var/log/remote:ro`, impidiendo modificar o borrar evidencia desde el panel web (`Read-only file system`).
- **Persistencia:** los registros sobreviven al reinicio o recreación de los contenedores al residir en el volumen compartido `./logs`.

## Despliegue rápido

```bash
mkdir -p logs
docker compose up -d --build
docker compose ps
```

### Prueba de envío de logs en tiempo real
```bash
logger -d -n 127.0.0.1 -P 514 -t cliente-vm "PRUEBA_CENTRALIZACION_LOGS $(date)"
```
*(Si usas el puerto publicado del host, envía al puerto `5514`: `logger -d -n 127.0.0.1 -P 5514 -t cliente-vm "PRUEBA_LOGS"`).*

### Verificación de solo lectura (`:ro`) en Webmin
```bash
docker exec webmin-logs touch /var/log/remote/test.txt
# Salida esperada: touch: cannot touch '/var/log/remote/test.txt': Read-only file system
```

Accede a Webmin en `https://127.0.0.1:10000` (cambia el argumento `WEBMIN_PASSWORD` en `webmin/Dockerfile` antes de construir).
