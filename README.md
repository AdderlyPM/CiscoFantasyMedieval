# Cisco's Fantasy Medieval RPG [Ultimate] — Railway (Forge 1.19.2, Java 17)

Despliega el **Server Pack** oficial en **Railway** con la imagen `itzg/minecraft-server`.
No necesitas API Key: el ZIP se descarga directo desde tu GitHub (enlace **RAW**).

## 1) Requisitos
- Railway (plan Hobby recomendado para 8G RAM)
- ZIP del **Server Pack** en tu repo (renómbralo por claridad a `carpg-ultimate-serverpack.zip`)
- Enlace RAW que termine en `.zip`:
  `https://github.com/<TU_USUARIO>/<TU_REPO>/raw/main/carpg-ultimate-serverpack.zip`

## 2) Dockerfile
```dockerfile
FROM itzg/minecraft-server:java17
EXPOSE 25565
```

## 3) Variables en Railway (Service → Variables)
Copia el contenido de `.env.example` y edita el enlace RAW/usuario.
Valores clave:
- `TYPE=CURSEFORGE`
- `VERSION=1.19.2`
- `CF_SERVER_MOD=<ENLACE RAW AL ZIP>`
- `MEMORY=8G`
- `OPS=rdnova`
- `ENABLE_WHITELIST=false`
- `FORCE_REDOWNLOAD=true` y `REMOVE_OLD_MODS=true` para evitar residuos.

> **Importante:** Usa **/raw/** en el enlace. Si usas **/blob/**, descargará HTML y fallará con “not a zip file”.

## 4) Storage (persistencia)
- Crea un **Volume** y móntalo en **`/data`**.
- Ahí se guardan mundo, mods y configuraciones.

## 5) Networking
- **Add TCP Proxy** → **Target Port:** `25565`.
- Conéctate desde Minecraft con el `host:puerto` que muestre Railway (p. ej. `xxxx.proxy.rlwy.net:12345`).

## 6) Primer arranque
- La imagen baja el ZIP desde tu GitHub, lo descomprime y arranca **Forge 1.19.2 (Java 17)**.
- La primera vez tarda varios minutos.

## 7) Troubleshooting
- **“not a zip file”** → el enlace no es RAW.
- **Pide Java 21 o baja 1.21.x** → faltó `VERSION=1.19.2` o quedó alguna variable `MINECRAFT_*` del template. Elimínalas.
- **Sigue usando descargas viejas** → usa `FORCE_REDOWNLOAD=true` y considera renovar el Volume en `/data`.

## 8) Alternativa sin TYPE=CURSEFORGE
Si prefieres evitar el flujo clásico de CurseForge, puedes usar:
```
TYPE=FORGE
VERSION=1.19.2
GENERIC_PACK=<ENLACE RAW .zip>
```
La imagen arranca Forge y aplica el ZIP como overrides.

---

**Listo!** Sube estos archivos a tu repo, ajusta el enlace RAW en las variables, crea el Volume en `/data` y el TCP Proxy a 25565, y ¡a jugar!
