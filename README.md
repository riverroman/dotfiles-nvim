# ⚙️ Neovim Dotfiles - Configuración Técnica

Esta es una configuración de **Neovim** altamente personalizada y moderna, construida sobre el framework **[LazyVim](https://www.lazyvim.org/)**. Diseñada para ofrecer una experiencia visualmente impresionante, fluida y optimizada para el desarrollo web (TypeScript, TailwindCSS, Astro, etc.) y de sistemas.

---

## 📂 Estructura del Proyecto

A continuación se detalla la arquitectura de directorios y la responsabilidad de cada archivo:

```mermaid
graph TD
    init[init.lua] --> lazy_config[lua/config/lazy.lua]
    lazy_config --> options[lua/config/options.lua]
    lazy_config --> keymaps[lua/config/keymaps.lua]
    lazy_config --> autocmds[lua/config/autocmds.lua]
    
    lazy_config --> plugins[lua/plugins/*.lua]
    plugins --> coding[coding.lua]
    plugins --> colorscheme[colorscheme.lua]
    plugins --> editor[editor.lua]
    plugins --> lsp[lsp.lua]
    plugins --> ts[treesitter.lua]
    plugins --> ui[ui.lua]

    keymaps --> discipline[lua/craftzdog/discipline.lua]
    keymaps --> hsl[lua/craftzdog/hsl.lua]
    keymaps --> lsp_util[lua/craftzdog/lsp.lua]
    init --> debug_util[lua/util/debug.lua]
```

### Detalle de Directorios y Archivos:
*   [init.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/init.lua): Punto de entrada de Neovim. Habilita el cargador de caché (`vim.loader`), expone la función de depuración global `dd` y carga la configuración de LazyVim.
*   `lua/config/`:
    *   [lazy.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/config/lazy.lua): Configuración de `lazy.nvim`. Gestiona la importación de extras (Astro, TypeScript, Prettier, TailwindCSS, Rust, ESLint) y de la carpeta `plugins`.
    *   [options.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/config/options.lua): Opciones globales de Neovim (espacios, indentación de 2, scroll lateral, uso de `fish` shell, etc.).
    *   [keymaps.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/config/keymaps.lua): Mapeo de teclas personalizado (atajos libres de registros, redimensionamiento de ventanas, pestañas y funciones de utilidad).
    *   [autocmds.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/config/autocmds.lua): Eventos automáticos (quitar modo paste al salir de insert y desactivar conceallevel en JSON y Markdown).
*   `lua/plugins/`:
    *   [colorscheme.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/plugins/colorscheme.lua): Configuración del tema principal (`solarized-osaka` con transparencia).
    *   [coding.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/plugins/coding.lua): Autocompletado, Copilot (con mapeo de aceptación `<C-l>`), rename incremental y sistema avanzado de incremento numérico/textual (`dial.nvim`).
    *   [editor.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/plugins/editor.lua): Configuración de Telescope (buscador interactivo y navegador de archivos integrado `sf`), visualización de colores hex/hsl en tiempo real y cierre masivo de buffers.
    *   [lsp.lua (plugins)](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/plugins/lsp.lua): Configuración de Mason y servidores LSP (TypeScript, Tailwind, CSS, HTML, Lua_LS).
    *   [treesitter.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/plugins/treesitter.lua): Resaltado de sintaxis sintáctico con soporte para múltiples lenguajes y playground.
    *   [ui.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/plugins/ui.lua): Elementos estéticos como Noice.nvim, Bufferline en formato pestañas, Incline.nvim (nombre de archivo flotante), Lualine y snacks.nvim.
*   `lua/craftzdog/`: Módulos de utilidad personalizados inspirados en Craftzdog.
    *   [discipline.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/craftzdog/discipline.lua): Evita malos hábitos de navegación (bloquea y avisa si se presiona repetidamente `h, j, k, l, +, -` más de 10 veces seguidas).
    *   [hsl.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/craftzdog/hsl.lua): Conversor de colores Hexadecimales a HSL directamente en el buffer activo.
    *   [lsp.lua (util)](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/craftzdog/lsp.lua): Toggles sencillos para autoformateo e Inlay Hints.
*   `lua/util/`:
    *   [debug.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/util/debug.lua): Utilidad de depuración personalizada `dd` (`dump`) que genera ventanas flotantes interactivas para inspeccionar variables en Lua y revisar fugas de extmarks/módulos.

---

## 🛠️ Características Principales

### 1. Interfaz de Usuario y Estética
*   **Tema Solarized Osaka**: Configurado de manera completamente transparente para integrarse con el emulador de terminal.
*   **Incline.nvim**: Muestra una elegante etiqueta flotante en la parte superior derecha de cada ventana con el nombre del archivo activo, su icono de lenguaje y el estado modificado (`[+]`).
*   **Bufferline en Modo Pestañas**: Los buffers abiertos se administran como pestañas reales del editor en lugar de la barra superior estándar de buffers de Neovim.
*   **Mensajería Moderna con Noice.nvim**: Redirecciona los mensajes de notificación al sistema operativo (utilizando `notify-send`) cuando Neovim pierde el enfoque para mantener al usuario al tanto de tareas en segundo plano.
*   **Snacks Dashboard**: Dashboard de inicio personalizado que da la bienvenida con un hermoso banner que dice "RIVER".

### 2. Atajos de Teclado Destacados (Keymaps)
*   **Operaciones Sin Registro**:
    *   `x` elimina caracteres sin sobreescribir el registro por defecto.
    *   `<Leader>p` y `<Leader>P` pegan el contenido del registro `0` (el último texto copiado con `y`) en modos normal y visual sin perderlo por eliminaciones intermedias.
    *   `<Leader>c` / `<Leader>C` y `<Leader>d` / `<Leader>D` realizan cambios y eliminaciones directo al registro negro `_`.
*   **Navegación e Incremento**:
    *   `+` y `-` mapeados para incrementar/decrementar de forma estándar o avanzada utilizando `dial.nvim` (soporta booleanos, fechas, semver, y constantes como `let` / `const`).
    *   `<C-a>` selecciona todo el buffer de forma instantánea.
    *   `te` abre una nueva pestaña del editor.
    *   `ss` y `sv` crean divisiones horizontales y verticales. Navegación rápida entre divisiones usando `sh`, `sj`, `sk`, `sl`.

### 3. Utilidades Avanzadas de Desarrollo
*   **Cowboy Discipline**: Avisa con un mensaje de advertencia (`"Hold it Cowboy! 🤠"`) si detecta spamming consecutivo (más de 10 veces) de teclas de movimiento rápido o incremento (`h, j, k, l, +, -`), incentivando el uso eficiente de saltos.
*   **Conversor Hex-to-HSL**: Presionando `<leader>r` se reemplazan automáticamente los códigos de colores hexadecimales `#ffffff` de la línea actual por su formato `hsl(...)`.
*   **Buscador Inteligente Telescope**:
    *   `;f` para búsqueda rápida de archivos (incluyendo ocultos).
    *   `;r` para búsqueda global por texto (*live grep*).
    *   `sf` abre un navegador de archivos interactivo en el directorio del buffer actual con soporte para crear archivos (`N` en modo normal) e ir al directorio padre (`h`).
    *   `\\` abre la lista de buffers abiertos.
    *   `;e` lista todos los diagnósticos LSP.
    *   `;s` lista nombres de funciones y variables de Treesitter.

### 4. LSP, Formateo y Autocompletado
*   **Mason**: Asegura la instalación y actualización automática de herramientas como `stylua`, `selene`, `luacheck`, `shellcheck`, `shfmt`, y servidores LSP para CSS, HTML, TypeScript, Tailwind y Lua.
*   **Inlay Hints Toggle**: Activación/desactivación rápida de inlay hints (información de tipos inline) con `<leader>i`.
*   **Autoformat Toggle**: Comando `:ToggleAutoformat` para habilitar o deshabilitar el formateo automático al guardar archivos de forma rápida.
*   **Blink.cmp**: Autocompletado ultra-rápido configurado con transparencias y ventanas flotantes optimizadas.
*   **Copilot**: Soporte oficial integrado. Presiona `<C-l>` para aceptar sugerencias completas, `<M-l>` para sugerencia por palabra y `<M-S-l>` para sugerencia por línea.

---

## 🚀 Instalación y Requisitos

Para clonar y poner en marcha esta configuración en tu máquina local:

### Requisitos Previos:
1.  **Neovim** >= v0.9.0 (recomendable última versión estable).
2.  **Fish Shell** (opcional, pero la configuración tiene `vim.opt.shell = "fish"` por defecto).
3.  **Git** y un compilador de C (para compilar parsers de Treesitter y Telescope FZF Native).
4.  Una **Nerd Font** (por ejemplo, *JetBrainsMono Nerd Font*) instalada en tu terminal.

### Pasos:
1.  Clona el repositorio en tu carpeta de configuraciones de Neovim (`~/.config/nvim`):
    ```bash
    git clone <URL_DE_TU_REPOSITORIO> ~/.config/nvim
    ```
2.  Inicia Neovim:
    ```bash
    nvim
    ```
3.  **Lazy.nvim** detectará la falta de plugins y comenzará la instalación automática de todas las dependencias.
4.  **Mason** descargará los formateadores, linteres y servidores LSP declarados.

---

## 🛠️ Depuración y Diagnóstico

Si estás desarrollando o modificando la configuración, tienes a tu disposición utilidades personalizadas en [debug.lua](file:///Users/rio/Desktop/dotfiles-nvim/nvim/lua/util/debug.lua):
*   `dd(...)` o `vim.print(...)`: Imprime cualquier estructura de datos Lua en una ventana flotante con coloración de sintaxis en tiempo real.
*   `:lua require("util.debug").extmark_leaks()`: Diagnostica posibles fugas de extmarks de NeoVim en buffers.
*   `:lua require("util.debug").module_leaks()`: Analiza el consumo de memoria de los módulos cargados en caché.