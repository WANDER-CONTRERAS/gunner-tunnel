# gunner-tunnel

Repositorio publico donde el servidor **Gunner / Evoluxe** publica automaticamente la URL actual del tunel de Cloudflare.

## Archivo

`tunnel.json` contiene la URL vigente:

``json
{
  "url": "https://ejemplo.trycloudflare.com",
  "actualizadoEn": "2026-12-21T00:00:00.0000000+00:00"
}
``

La app lee este archivo al iniciar y usa la URL indicada en `url` para conectarse al servidor.

- No contiene contraseñas ni datos privados.
- El servidor actualiza el archivo cada vez que se enciende Cloudflare.