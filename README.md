# Minecraft Java NeoForge

Repositorio base para el servidor Java con NeoForge usando Docker.

## Contenido importante

- `docker-compose.yml`: levanta el servidor con la imagen `itzg/minecraft-server`.
- `mods-server/`: mods que realmente carga el servidor.
- `mods-cliente/`: pack completo para clientes, incluyendo mods solo visuales o de interfaz.
- `data/config/`: configuraciones persistentes de mods.
- `data/defaultconfigs/`: configuraciones por defecto para nuevos mundos.
- `data/kubejs/`: scripts y contenido personalizado de KubeJS.
- `data/server.properties`: configuracion principal del servidor.
- `data/user_jvm_args.txt`: ajustes extra de JVM si los usas.

## Lo que no se versiona

El `.gitignore` deja fuera:

- mundos y datos de jugadores;
- logs, crash reports y caches;
- librerias instaladas por NeoForge;
- archivos generados por el runtime;
- exportaciones `.zip`.

Esto mantiene el repo mas limpio para GitHub y evita subir basura generada por el servidor.

## Levantar el servidor

```bash
docker compose up -d
```

## Notas

- El contenedor monta `./mods-server` en `/data/mods`, asi que esa carpeta es la fuente real de mods del servidor.
- `mods-cliente/` sirve para compartir el pack del lado cliente.
- Si mas adelante quieres publicar el pack del cliente, conviene usar Releases de GitHub o un gestor de mods en vez de subir archivos comprimidos grandes al repo.
