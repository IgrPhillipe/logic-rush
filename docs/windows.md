# Windows

**Pré-requisitos** (instalar uma vez):

1. [w64devkit](https://github.com/skeeto/w64devkit/releases) — extrair em `C:\raylib\w64devkit`
2. [Raylib](https://github.com/raysan5/raylib/releases) — extrair em `C:\raylib\raylib`

**Executar** (via Git Bash, CMD ou terminal do w64devkit):

```bat
make run
```

**Ou** duplo-clique em `run.bat` se o executável já estiver compilado.

**Raylib em outro diretório?** Override via variável de ambiente:

```bat
set RAYLIB_PATH=D:\libs\raylib && make run
```
