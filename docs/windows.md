# Windows

**Pré-requisitos** (instalar uma vez):

1. [w64devkit](https://github.com/skeeto/w64devkit/releases) — extrair em `C:\raylib\w64devkit`
2. [Raylib](https://github.com/raysan5/raylib/releases) — extrair em `C:\raylib\raylib`, com `include\` e `lib\` diretamente nessa pasta. Definir antes de executar: `set "RAYLIB_PATH=C:\raylib\raylib"`.

**Executar** (no terminal do w64devkit, ou em outro terminal com `make` no PATH):

```bat
make run
```

**Ou** duplo-clique em `run.bat` se o executável já estiver compilado.

**Raylib em outro diretório?** O `Makefile` procura o `pkg-config`, `C:\raylib\raylib\src` e os caminhos do MSYS2 e do MinGW. Se o `raylib.h` estiver em outro lugar, como num pacote com `include\` e `lib\`, definir `RAYLIB_PATH`:

```bat
set "RAYLIB_PATH=D:\libs\raylib" && make run
```
