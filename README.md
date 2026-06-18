# Port Watcher

Port Watcher es una herramienta simple para Linux creada con **Rust + Tauri**.

Permite ver puertos activos, buscar procesos, copiar un reporte técnico y cerrar procesos desde una interfaz liviana.

## Objetivo

Crear una app chica, directa y útil para desarrollo local.

Nada de dashboard gigante.
Nada de features infladas.
Solo lo importante:

- Ver puertos activos
- Buscar por puerto, proceso o PID
- Copiar reporte
- Cerrar procesos con confirmación

## Tecnologías

- Rust
- Tauri
- HTML
- CSS
- JavaScript
- Linux `ss`
- Linux `kill`

## Estructura

```txt
port-watcher/
├── src/
│   ├── main.js
│   ├── app.js
│   └── styles.css
│
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   └── src/
│       ├── main.rs
│       ├── commands.rs
│       ├── ports.rs
│       ├── processes.rs
│       └── models.rs
│
├── index.html
├── package.json
└── README.md# Port-Watcher
