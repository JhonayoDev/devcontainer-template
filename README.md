# devcontainer-template

Template de devcontainer para proyectos Java. Compatible con IntelliJ IDEA, VS Code y GitHub Codespaces.

## Stack incluido

- Java 21 (via sdkman, configurable)
- Maven + Gradle
- Docker-in-Docker (para servicios adicionales)

## Uso

### Proyecto nuevo
```bash
gh repo create mi-proyecto --template JhonayoDev/devcontainer-template --clone
cd mi-proyecto
```

### Proyecto existente
```bash
cp -r /path/to/devcontainer-template/.devcontainer ./
```

## Configurar la versión de Java

Editar `.devcontainer/devcontainer.json`:
```json
"ghcr.io/devcontainers/features/java:1": {
  "version": "17"
}
```

## Activar base de datos

Descomentar el servicio en `.devcontainer/docker-compose.yml` y agregar al `devcontainer.json`:
```json
"dockerComposeFile": ["docker-compose.yml"],
"service": "app"
```

## Capa personal (Neovim + SSH)

Si usás Neovim en lugar de IntelliJ, creá un `docker-compose.override.yml` local
(ya está en `.gitignore`) con tu configuración personal.
