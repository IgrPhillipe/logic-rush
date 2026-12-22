# Placar de Líderes ao Vivo

O Logic Rush inclui um **visualizador de placar independente** que pode rodar em paralelo com o jogo — ideal para eventos, apresentações ou um segundo monitor.

## Como funciona

- O viewer abre em uma janela separada com o placar animado
- Detecta automaticamente quando uma nova partida termina e o `.dat` é atualizado
- Exibe flash **"ATUALIZADO!"** e anima a nova entrada
- Indicador **"AO VIVO"** pulsante confirma que o monitoramento está ativo
- **F11** = tela cheia (**Ctrl+F** no macOS) · **ESC** = fechar
- Rodar a partir da raiz do repositório, onde ficam `logicRushRanking.dat` e `assets/`

## Como usar no Windows

**Só o placar** (sem o jogo):

```bat
run_ranking.bat
```

**Jogo + placar juntos** (recomendado para eventos):

```bat
run_both.bat
```

O `run_both.bat` compila tudo automaticamente se necessário, abre o viewer numa janela separada e em seguida lança o jogo.

## Como usar no Linux / macOS

```bash
# Compilar tudo (jogo + viewer)
make all

# Abrir o viewer em background e depois o jogo
./ranking_viewer &
make run
```

## Compilar manualmente

```bash
make all          # compila logic_rush + ranking_viewer
make run_viewer   # compila e abre só o viewer
```
