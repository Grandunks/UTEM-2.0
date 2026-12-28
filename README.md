# UTEM 2.0 — Auto-actualizador Packwiz

Este repositorio mantiene sincronizados automáticamente los mods, configuraciones (`config/`), traducciones (`UTEM-Espanol.zip`) y el mod propio (`utem_overenchant`) de **UTEM 2.0** (NeoForge `1.21.1` - `21.1.268`).

> **No sobrescribe** tus controles (`options.txt`), capturas ni lista de servidores (`servers.dat`).

## Configuración única para jugadores (Modrinth App)

1. Importa **`UTEM-2.0-AMIGOS.mrpack`** (ya incluye `packwiz-installer-bootstrap.jar`).
2. En Modrinth App, abre los **Ajustes (⚙️)** de la instancia → pestaña **Java and memory** / **Launch commands**.
3. En **Pre-launch command** pega esta línea:
   ```text
   java -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Grandunks/UTEM-2.0/main/pack.toml
   ```
   *(Si Windows dice que no encuentra `java`, usa la ruta completa al `javaw.exe` / `java.exe` de tu PC o instala Java 21.)*
4. ¡Listo! Cada vez que pulses **Play**, el cliente revisará GitHub y descargará **solo** los archivos nuevos o modificados.
