# My Vim Configuration (CP-Optimized)

A minimalist and efficient `.vimrc` designed for Competitive Programming and C/C++ development.

## Key Features
* **Auto-Compilation:** Integrated shortcuts for GCC/G++ (C++17).
* **Hybrid Line Numbers:** Switches between relative and absolute line numbers depending on your mode (great for jumping lines).
* **Smart Brackets:** Auto-closing braces and parentheses to speed up coding.
* **Clipboard Sync:** Uses the system clipboard (`+`) by default.
* **Fast Escaping:** Use `jk` in insert mode to return to normal mode.

## ⌨️ Custom Shortcuts

| Key | Action |
|-----|--------|
| `F8` | Save and Compile C program |
| `F9` | Save and Compile C++17 program |
| `F10` | Run the compiled C++ executable |
| `Ctrl + C` | Comment/Uncomment the current line |
| `jk` | Escape Insert Mode |

## 🛠️ Installation
1. Clone the repository.
2. Move the file to your home directory:
   ```bash
   cp .vimrc ~/.vimrc
