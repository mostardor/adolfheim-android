# 🧩 Mods guide · Guia de mods

[🇬🇧 English](#-english) · [🇧🇷 Português](#-português)

---

## 🇬🇧 English

A mod is a `.zip` with:

| File | What for |
|---|---|
| `mod.json` | `{"id": "my-mod", "name": "My mod", "description": "What it does"}`. The `id` uses only `a-z`, `0-9`, `-` and `_`. |
| `main.lua` | The script. |
| `icon.png` | Card picture (optional, 640x240). |

**Install:** copy the `.zip` to the phone, open the launcher, **Mods** tab, **Import mod**. Importing again with the same `id` updates it. You can also install and update mods from the public store in the same tab. No game build is needed.

**Pictures for `port.image`:** `.png` files in the `.zip`, up to 2 MB each.

**Options (0.4.2 or newer):** `mod.json` may have an `options` list; the launcher shows them on the mod's card and the script reads them with `port.option(key)`:

```json
"options": [
  {"key": "big", "name": "Big text", "type": "toggle", "default": false},
  {"key": "size", "name": "Size", "type": "number", "min": 10, "max": 80, "step": 5, "default": 36},
  {"key": "corner", "name": "Corner", "type": "choice", "values": ["Left", "Right"], "default": "Left"}
]
```

### Functions the game calls (all optional)

| Function | When |
|---|---|
| `onUpdate(dt)` | every frame |
| `onLevelStart()` / `onLevelEnd()` | when entering and leaving a level |
| `onHit(judgement)` | on every hit or miss: `XPerfect`, `LatePerfect`, `TooEarly`, `FailMiss`... |
| `onDeath()` / `onWin()` | when you die and when you finish the level (0.4.2) |
| `onBeat(beat)` | on every beat of the song (0.4.2) |

### What the script can use

| Call | Result |
|---|---|
| `port.text(id, text, x, y, size, "#RRGGBB")` | writes or updates a text on screen; `x` and `y` go from 0 to 1 from the top left corner (up to 20 texts) |
| `port.removeText(id)` | removes the text |
| `port.rect(id, x, y, width, height, "#RRGGBBAA", rotation)` / `port.removeRect(id)` | rectangle on screen, sizes from 0 to 1 (up to 60) (0.4.2) |
| `port.image(id, "file.png", x, y, width, height, opacity, rotation)` / `port.removeImage(id)` | picture on screen (up to 20) (0.4.2) |
| `port.option(key)` | value the player chose for an option (0.4.2) |
| `port.save(key, value)` / `port.load(key, default)` | keeps a number, text or true/false between sessions; saving `nil` deletes it (0.4.2) |
| `port.playing()`, `port.deaths()` | is the player in control?, number of deaths (0.4.2) |
| `port.bpm()`, `port.songTime()` | current BPM, song position in seconds (0.4.2) |
| `port.tile()`, `port.tiles()`, `port.progress()` | current tile, total tiles, progress from 0 to 1 (0.4.2) |
| `port.aspect()` | screen width divided by height (0.4.2) |
| `port.inLevel()` | are you in a level? |
| `port.levelName()` | level name |
| `port.time()`, `port.clock()`, `port.fps()` | seconds since the app opened, clock time, frames per second |
| `port.log(text)` or `print(text)` | writes to the app log |

The script has no access to files, the internet or the system. An error, or a loop that takes too long, turns the mod off and the warning shows on its card. Script mods do not run in online rooms.

The **Counter** mod ships with the app ([`examples/contador.zip`](examples/contador.zip)). Its `id` (`contador`) is reserved: change the `id` when you use it as a template.

---

## 🇧🇷 Português

Um mod é um `.zip` com:

| Arquivo | Para quê |
|---|---|
| `mod.json` | `{"id": "meu-mod", "name": "Meu mod", "description": "O que faz"}`. O `id` usa só `a-z`, `0-9`, `-` e `_`. |
| `main.lua` | O script. |
| `icon.png` | Figura do cartão (opcional, 640x240). |

**Instalar:** copie o `.zip` para o celular, abra o launcher, aba **Mods**, **Importar mod**. Importar de novo com o mesmo `id` atualiza. Também dá para instalar e atualizar mods da loja pública na mesma aba. Nenhuma build do jogo é necessária.

**Figuras para `port.image`:** arquivos `.png` dentro do `.zip`, até 2 MB cada.

**Opções (0.4.2 ou mais nova):** o `mod.json` pode ter uma lista `options`; o launcher as mostra no cartão do mod e o script lê com `port.option(chave)`:

```json
"options": [
  {"key": "grande", "name": "Texto grande", "type": "toggle", "default": false},
  {"key": "tamanho", "name": "Tamanho", "type": "number", "min": 10, "max": 80, "step": 5, "default": 36},
  {"key": "canto", "name": "Canto", "type": "choice", "values": ["Esquerda", "Direita"], "default": "Esquerda"}
]
```

### Funções que o jogo chama (todas opcionais)

| Função | Quando |
|---|---|
| `onUpdate(dt)` | todo quadro |
| `onLevelStart()` / `onLevelEnd()` | ao entrar e sair de uma fase |
| `onHit(julgamento)` | a cada acerto ou erro: `XPerfect`, `LatePerfect`, `TooEarly`, `FailMiss`... |
| `onDeath()` / `onWin()` | ao morrer e ao terminar a fase (0.4.2) |
| `onBeat(batida)` | a cada batida da música (0.4.2) |

### O que o script pode usar

| Chamada | Resultado |
|---|---|
| `port.text(id, texto, x, y, tamanho, "#RRGGBB")` | escreve ou atualiza um texto na tela; `x` e `y` de 0 a 1 a partir do canto de cima à esquerda (máximo 20 textos) |
| `port.removeText(id)` | apaga o texto |
| `port.rect(id, x, y, largura, altura, "#RRGGBBAA", giro)` / `port.removeRect(id)` | retângulo na tela, medidas de 0 a 1 (máximo 60) (0.4.2) |
| `port.image(id, "arquivo.png", x, y, largura, altura, opacidade, giro)` / `port.removeImage(id)` | figura na tela (máximo 20) (0.4.2) |
| `port.option(chave)` | valor que o jogador escolheu para uma opção (0.4.2) |
| `port.save(chave, valor)` / `port.load(chave, padrão)` | guarda número, texto ou verdadeiro/falso entre sessões; salvar `nil` apaga (0.4.2) |
| `port.playing()`, `port.deaths()` | o jogador está no controle?, número de mortes (0.4.2) |
| `port.bpm()`, `port.songTime()` | BPM atual, posição da música em segundos (0.4.2) |
| `port.tile()`, `port.tiles()`, `port.progress()` | bloco atual, total de blocos, progresso de 0 a 1 (0.4.2) |
| `port.aspect()` | largura da tela dividida pela altura (0.4.2) |
| `port.inLevel()` | está numa fase? |
| `port.levelName()` | nome da fase |
| `port.time()`, `port.clock()`, `port.fps()` | segundos desde a abertura, hora, quadros por segundo |
| `port.log(texto)` ou `print(texto)` | escreve no registro do app |

O script não tem acesso a arquivos, internet nem ao sistema. Um erro, ou um laço que demore demais, desliga o mod e o aviso aparece no cartão dele. Em salas online os mods de script não rodam.

O mod **Contador** já vem no app ([`examples/contador.zip`](examples/contador.zip)). O `id` dele (`contador`) é reservado: ao usar como modelo, troque o `id`.
