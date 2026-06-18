cat > README.md <<'EOF'
<div align="center">

# ⚡ Port Watcher

### 🧭 Monitor local de puertos para Linux hecho con Rust + Tauri

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=24&duration=2800&pause=900&color=0F62FE&center=true&vCenter=true&width=720&lines=Ver+puertos+activos+en+Linux;Buscar+procesos+por+puerto%2C+PID+o+nombre;Copiar+reportes+t%C3%A9cnicos;Cerrar+procesos+con+confirmaci%C3%B3n;Proyecto+personal+para+practicar+Rust" alt="Typing animation" />

<br />

![Rust](https://img.shields.io/badge/Rust-Backend-000000?style=for-the-badge&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-Desktop-0F62FE?style=for-the-badge&logo=tauri&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_First-Technical_Tool-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<br />

Port Watcher es una herramienta simple, liviana y técnica para Linux.  
Permite ver qué puertos están activos, identificar procesos, buscar rápido, copiar reportes y cerrar procesos de forma controlada.

</div>

---

## 🧩 Sobre el proyecto

Port Watcher es un proyecto personal creado para practicar y aprender Rust aplicado a herramientas reales de escritorio.

La idea no es construir una plataforma enorme ni una suite corporativa de 47 módulos.  
El objetivo es mucho más concreto:

> Crear una aplicación chica, funcional, elegante y útil para Linux, usando Rust + Tauri.

Este proyecto nace como práctica técnica para entender mejor:

- Cómo crear aplicaciones de escritorio con Tauri.
- Cómo conectar JavaScript con Rust.
- Cómo ejecutar comandos del sistema desde Rust.
- Cómo procesar información real del sistema operativo.
- Cómo construir una UI limpia, técnica y mantenible.
- Cómo hacer una herramienta Linux-first sin usar Electron.

---

## 🎯 Objetivo

Port Watcher sirve para detectar rápidamente qué puertos están activos en tu sistema Linux.

Casos de uso:

- Ver si localhost:3000 está ocupado.
- Detectar si Vite está corriendo en 5173.
- Ver si PostgreSQL está usando 5432.
- Encontrar procesos Node, Rust, Python, Docker o PostgreSQL.
- Copiar un reporte técnico.
- Cerrar un proceso que está bloqueando un puerto.

---

## ✨ Funciones principales

- 🔎 Ver puertos TCP y UDP activos.
- 🧠 Ver nombre del proceso asociado.
- 🆔 Ver PID del proceso.
- 🌐 Ver dirección local.
- 🚦 Ver estado de conexión.
- 🔍 Buscar por puerto, proceso, PID o protocolo.
- 📋 Copiar reporte técnico.
- 🔄 Refrescar la lista.
- 🛑 Cerrar procesos con confirmación.
- 🐧 Enfoque Linux-first.
- ⚡ Sin Electron.
- 🎨 Interfaz blanca, azul, negra, fina y técnica.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| 🦀 Rust | Backend nativo, comandos del sistema y procesamiento |
| 🪟 Tauri | Aplicación de escritorio liviana |
| 🧱 HTML | Estructura visual |
| 🎨 CSS | Interfaz minimalista y responsive |
| ⚙️ JavaScript | Lógica del frontend |
| ⚡ Vite | Servidor frontend en desarrollo |
| 🐧 ss | Lectura de puertos activos en Linux |
| 🛑 kill | Cierre controlado de procesos |

---

## 🦀 ¿Por qué Rust?

Rust se usa para la parte nativa del sistema porque permite construir herramientas rápidas, seguras y eficientes.

En este proyecto Rust se encarga de:

- Ejecutar comandos del sistema.
- Leer puertos activos.
- Procesar la salida de ss.
- Extraer puerto, protocolo, PID y proceso.
- Cerrar procesos con kill -TERM.
- Devolver datos al frontend de forma estructurada.

---

## 🪟 ¿Por qué Tauri?

Tauri permite crear aplicaciones de escritorio livianas usando un frontend web y un backend nativo en Rust.

A diferencia de Electron, Tauri no levanta un Chromium completo por cada app.

Eso significa:

- Menor consumo de RAM.
- Binarios más livianos.
- Mejor integración con Linux.
- Backend nativo en Rust.
- Menos procesos innecesarios.
- Mejor foco técnico.

---

## 🧭 Alcance de la versión 1

La versión 1 tiene alcance cerrado.

Incluye:

- Ver puertos.
- Buscar puertos.
- Copiar reporte.
- Cerrar procesos.

No incluye:

- Dashboard avanzado.
- Historial.
- Favoritos.
- Alertas.
- Base de datos.
- Sincronización.
- IA.
- Plugins.
- Marketplace.
- Notificaciones permanentes.

El foco es mantener una herramienta chica, clara y bien terminada.

---

## 📁 Estructura del proyecto

<pre>
port-watcher/
├── package.json
├── package-lock.json
├── index.html
├── README.md
├── src/
│   ├── main.js
│   ├── app.js
│   └── styles.css
│
└── src-tauri/
    ├── Cargo.toml
    ├── build.rs
    ├── tauri.conf.json
    ├── icons/
    │   └── icon.png
    │
    └── src/
        ├── main.rs
        ├── commands.rs
        ├── ports.rs
        ├── processes.rs
        └── models.rs
</pre>

---

## 📄 Descripción de archivos

### 📦 package.json

Archivo principal del frontend.

Define:

- Nombre del proyecto.
- Versión.
- Scripts npm.
- Dependencias de desarrollo.
- Vite.
- Tauri CLI.

Scripts principales:

<pre>
npm run dev
npm run build
npm run tauri
npm run frontend:dev
npm run frontend:build
</pre>

---

### 🌐 index.html

Archivo HTML principal de la app.

Contiene:

- Header.
- Buscador.
- Botones.
- Estadísticas.
- Tabla de puertos.
- Modal de confirmación.
- Carga del script principal.

---

### ⚙️ src/main.js

Punto de entrada del frontend.

Flujo:

1. Espera que cargue el DOM.
2. Importa initPortWatcher.
3. Inicializa la app.

---

### 🧠 src/app.js

Archivo principal de lógica frontend.

Responsabilidades:

- Conectar con Rust usando Tauri.
- Pedir la lista de puertos.
- Guardar estado local.
- Aplicar filtros.
- Renderizar tabla.
- Actualizar estadísticas.
- Copiar reporte.
- Abrir modal de confirmación.
- Pedir cierre de procesos.
- Refrescar datos.

Funciones principales:

<pre>
initPortWatcher()
loadPorts()
applyFilter()
renderPorts()
renderStats()
copyReport()
createReport()
openKillModal()
closeKillModal()
confirmKillProcess()
invokeCommand()
</pre>

---

### 🎨 src/styles.css

Archivo completo de estilos.

Define una interfaz:

- Minimalista.
- Técnica.
- Blanca.
- Azul.
- Negra.
- Fina.
- Responsive.
- Sin glow.
- Sin estética gamer.
- Sin ruido visual.

---

### 🦀 src-tauri/Cargo.toml

Archivo de configuración Rust.

Define:

- Nombre del crate.
- Versión.
- Edición Rust.
- Dependencias.
- Build dependencies.

Dependencias principales:

<pre>
tauri
serde
tauri-build
</pre>

---

### 🧱 src-tauri/build.rs

Archivo requerido por Tauri para el proceso de build.

Ejecuta:

<pre>
tauri_build::build()
</pre>

---

### ⚙️ src-tauri/tauri.conf.json

Configuración principal de Tauri.

Define:

- Nombre del producto.
- Versión.
- Identificador.
- Comando de desarrollo.
- Comando de build.
- URL de desarrollo.
- Carpeta final del frontend.
- Tamaño de ventana.
- Configuración de bundle.

Configuración clave:

<pre>
"devUrl": "http://127.0.0.1:5173"
</pre>

---

### 🖼️ src-tauri/icons/icon.png

Ícono de la aplicación.

Tauri lo necesita para crear correctamente la ventana y los paquetes de escritorio.

---

### 🚀 src-tauri/src/main.rs

Punto de entrada del backend Rust/Tauri.

Responsabilidades:

- Declarar módulos.
- Crear la app Tauri.
- Registrar comandos.
- Ejecutar la ventana principal.

Comandos registrados:

<pre>
get_ports
kill_process
</pre>

---

### 📐 src-tauri/src/models.rs

Define los modelos de datos compartidos entre Rust y JavaScript.

Modelo principal:

<pre>
PortInfo
</pre>

Campos:

<pre>
protocol
state
local_address
port
pid
process_name
</pre>

---

### 🔌 src-tauri/src/commands.rs

Puente entre frontend y backend.

Expone comandos Tauri:

<pre>
get_ports()
kill_process(pid)
</pre>

Desde JavaScript se llaman con invoke.

---

### 🌐 src-tauri/src/ports.rs

Archivo encargado de leer los puertos activos del sistema.

Utiliza:

<pre>
ss -H -tunlp
</pre>

Responsabilidades:

- Ejecutar ss.
- Leer stdout.
- Parsear líneas.
- Extraer protocolo.
- Extraer estado.
- Extraer dirección local.
- Extraer puerto.
- Extraer PID.
- Extraer nombre del proceso.
- Ordenar resultados.
- Devolver Vec PortInfo.

---

### 🛑 src-tauri/src/processes.rs

Archivo encargado de cerrar procesos.

Utiliza:

<pre>
kill -TERM PID
</pre>

Responsabilidades:

- Validar PID.
- Ejecutar kill.
- Evitar cerrar PID 0.
- Devolver error si falla.

Port Watcher usa TERM en vez de KILL porque es una señal más segura y prolija.

---

## 🔁 Flujo interno

### Lectura de puertos

<pre>
1. El usuario abre Port Watcher.
2. El frontend ejecuta initPortWatcher().
3. JavaScript llama a invoke("get_ports").
4. Tauri envía la llamada a Rust.
5. Rust ejecuta ss -H -tunlp.
6. Rust procesa la salida.
7. Rust genera una lista Vec PortInfo.
8. Tauri devuelve JSON al frontend.
9. JavaScript renderiza la tabla.
10. La UI muestra puertos, procesos y PID.
</pre>

---

### Búsqueda

<pre>
1. El usuario escribe en el buscador.
2. JavaScript toma el texto.
3. Filtra localmente la lista de puertos.
4. Compara contra protocolo, estado, dirección local, puerto, PID y proceso.
5. Renderiza solo los resultados coincidentes.
</pre>

La búsqueda es local y rápida.  
No vuelve a ejecutar Rust en cada tecla.

---

### Copiar reporte

<pre>
1. El usuario presiona "Copiar reporte".
2. JavaScript genera un texto técnico.
3. Incluye fecha, total visible y tabla resumida.
4. Usa navigator.clipboard.writeText().
5. El reporte queda en el portapapeles.
</pre>

Formato del reporte:

<pre>
PORT WATCHER - REPORTE LOCAL
Fecha: ...
Total visible: ...

PROTOCOLO | ESTADO | DIRECCION LOCAL | PUERTO | PROCESO | PID
------------------------------------------------------------
tcp | LISTEN | 127.0.0.1:3000 | 3000 | node | 1234
</pre>

---

### Cerrar proceso

<pre>
1. El usuario presiona "Cerrar".
2. La app abre un modal de confirmación.
3. El usuario confirma.
4. JavaScript llama invoke("kill_process", { pid }).
5. Rust ejecuta kill -TERM PID.
6. Si funciona, la app refresca la lista.
7. Si falla, muestra el error.
</pre>

---

## 💻 Requisitos

Sistema recomendado:

- Linux.

Dependencias necesarias:

- Rust.
- Cargo.
- Node.js.
- npm.
- Tauri CLI.
- Vite.
- iproute2.
- WebKitGTK.

En Arch Linux / Omarchy / derivados:

<pre>
sudo pacman -S rust nodejs npm webkit2gtk-4.1 base-devel curl wget file openssl appmenu-gtk-module libappindicator-gtk3 librsvg iproute2
</pre>

---

## 🚀 Instalación

Entrar al proyecto:

<pre>
cd /run/media/matias/Server/port-watcher/port-watcher
</pre>

Instalar dependencias:

<pre>
npm install
</pre>

Ejecutar en desarrollo:

<pre>
npm run dev
</pre>

---

## 📦 Build de producción

Compilar:

<pre>
npm run build
</pre>

Esto ejecuta:

<pre>
vite build
tauri build
</pre>

El frontend final queda en:

<pre>
dist/
</pre>

Los paquetes generados por Tauri quedan en:

<pre>
src-tauri/target/release/bundle/
</pre>

---

## 🧪 Comandos útiles

Ver estructura:

<pre>
find . -maxdepth 3 -type f | sort
</pre>

Ejecutar app:

<pre>
npm run dev
</pre>

Limpiar dependencias frontend:

<pre>
rm -rf node_modules package-lock.json
npm install
</pre>

Ver puertos manualmente:

<pre>
ss -H -tunlp
</pre>

Ver procesos:

<pre>
ps aux
</pre>

Cerrar proceso manualmente:

<pre>
kill -TERM PID
</pre>

Forzar cierre manualmente:

<pre>
kill -KILL PID
</pre>

Port Watcher no usa kill -KILL por defecto.

---

## 🧯 Problemas comunes

### No existe package.json

Causa:

Estás parado en la carpeta incorrecta.

Solución:

<pre>
cd /run/media/matias/Server/port-watcher/port-watcher
npm install
</pre>

---

### devUrl no es una URI

Causa:

Tauri v2 necesita una URL válida en devUrl.

Solución usada:

<pre>
"devUrl": "http://127.0.0.1:5173"
</pre>

---

### can't find library port_watcher_lib

Causa:

Cargo.toml declaraba una librería, pero no existía src/lib.rs.

Solución:

Eliminar el bloque [lib].

Este proyecto funciona como binario con main.rs.

---

### Error con icon.png

Causa:

Tauri necesita un ícono válido.

Solución:

Crear un PNG válido en:

<pre>
src-tauri/icons/icon.png
</pre>

---

## 🔐 Seguridad

Port Watcher no cierra procesos automáticamente.

Reglas actuales:

- No mata procesos sin confirmación.
- No usa kill -KILL.
- No ejecuta comandos arbitrarios ingresados por el usuario.
- No requiere conexión a internet.
- No envía datos fuera del equipo.
- No guarda historial.
- No usa base de datos.

La señal usada para cerrar procesos es:

<pre>
kill -TERM PID
</pre>

Esto permite que el proceso cierre de forma más limpia.

---

## ⚠️ Limitaciones

Port Watcher es una herramienta básica.

Limitaciones actuales:

- Solo está pensado para Linux.
- Depende del comando ss.
- Algunos procesos pueden no mostrar nombre sin permisos elevados.
- Algunos puertos pueden no mostrar PID si el usuario no tiene permisos.
- No tiene historial.
- No tiene favoritos.
- No tiene alertas.
- No tiene monitoreo en segundo plano.
- No tiene dashboard avanzado.

Estas limitaciones son intencionales para mantener el proyecto simple.

---

## 🎨 Diseño visual

La interfaz está pensada con un enfoque:

- Minimalista.
- Técnico.
- Claro.
- Elegante.
- Blanco.
- Azul.
- Negro.
- Sin glow.
- Sin estética gamer.
- Sin ruido visual.

Principios de UI:

- Buena legibilidad.
- Jerarquía clara.
- Cards limpias.
- Tabla técnica.
- Acciones visibles.
- Confirmaciones claras.
- Responsive.

---

## 📌 Alcance definitivo

Port Watcher v1 tiene alcance cerrado.

Incluye:

- Ver puertos.
- Buscar puertos.
- Copiar reporte.
- Cerrar procesos.

No incluye:

- Dashboard avanzado.
- Historial.
- Favoritos.
- Alertas.
- Sistema de usuarios.
- Base de datos.
- Sincronización.
- IA.
- Plugins.
- Marketplace.
- Notificaciones permanentes.

La idea es crear una herramienta técnica que abre, resuelve y no molesta.

---

## 🧭 Roadmap

No hay roadmap de escalado.

Pendientes razonables solo si hacen falta:

- Mejorar parseo de ss.
- Mejorar compatibilidad con distintos formatos de salida.
- Agregar ícono final profesional.
- Generar AppImage.
- Generar paquete .deb.
- Revisar permisos en procesos del sistema.

Nada más.

---

## 🧠 Filosofía

Port Watcher se construyó bajo una premisa simple:

> Una app chica bien hecha vale más que una app gigante que no termina nunca.

El proyecto prioriza:

- Claridad.
- Velocidad.
- Bajo consumo.
- Utilidad real.
- Mantenibilidad.
- Control técnico.

---

## 👤 Autor

Proyecto creado como herramienta personal para Linux y como práctica de aprendizaje con Rust.

Objetivo personal:

> Practicar Rust construyendo una aplicación real, simple y útil, conectada al sistema operativo, con una interfaz clara y una arquitectura fácil de entender.

---

## 📜 Licencia

Este proyecto es de uso personal.

El código puede estar publicado para transparencia, documentación o revisión técnica, pero no necesariamente implica que sea open source.

---

<div align="center">

## ⚡ Resumen ejecutivo

Port Watcher es una app Linux-first hecha con Rust + Tauri para ver puertos activos, buscar procesos, copiar reportes y cerrar procesos de forma controlada.

Es simple, técnica, liviana y con una UI limpia.

No intenta ser una plataforma.  
No intenta competir con herramientas gigantes.  
Resuelve un problema concreto del día a día en desarrollo local.

<br />

![Rust](https://img.shields.io/badge/Made_with-Rust-black?style=for-the-badge&logo=rust)
![Tauri](https://img.shields.io/badge/Desktop-Tauri-0F62FE?style=for-the-badge&logo=tauri)
![Linux](https://img.shields.io/badge/Linux-First-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>
EOF
