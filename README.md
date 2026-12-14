# Creator — Tamagotchi da BitDogLab v6

Um cachorro roxo de orelhas azuis que mora na **matriz de LEDs 5x5**. Ele fica com fome, fica triste, fica cansado, dorme, pisca, mexe as orelhas — e você cuida dele pelo **menu no display OLED**. Tem também **dois jogos** (a cobrinha e um Tetris), uma **loja com comidas, coleiras e caixas misteriosas**, **carinho** e **cronômetro**.

O estado é salvo na placa (`tama.json`), então o Creator continua do jeito que você deixou quando desliga e liga de novo.

---

## Arquivos desta pasta

| Arquivo | Para que serve |
|---|---|
| `main.py` | O **carregador**: roda o jogo em pedaços (evita o MemoryError) — copie para a placa |
| `jogo.py` | O jogo inteiro (personagens, loja, coleiras, jogos) — copie para a placa |
| `ssd1306.py` | Biblioteca do display OLED (não precisa entender, só copiar) |

> **Download rápido:** pegue os 3 arquivos na aba **Releases** deste repositório (ou baixe o repositório inteiro em *Code → Download ZIP*). Use sempre a release mais recente.

### Por que dois arquivos (main.py + jogo.py)?

O firmware com WiFi (Pico W) reserva uma parte da RAM para o rádio, e compilar o jogo inteiro de uma vez (78 KB) estoura a memória (`MemoryError: allocating 229 bytes`). O jogo agora está cheio de marcadores `#@BLOCO`, e o `main.py` lê o `jogo.py` **linha por linha**, executando cada pedaço — a memória usada de uma vez é mínima, e o jogo inteiro funciona em qualquer firmware MicroPython do Pico.

---

## Onde cada coisa aparece

- **Matriz 5x5** → o Creator (o personagem)
- **Display OLED** → menu, barras de status, mensagens, cobrinha e **Tetris**
- **LED RGB** → muda de cor conforme o humor
- **Buzzer** → sons das ações e do jogo

---

## Passo a passo (só na primeira vez)

### 1. Instalar a Thonny
Baixe em https://thonny.org e instale normalmente.

### 2. Gravar o MicroPython na placa
- Baixe o firmware:
  - Pico **W**: https://micropython.org/download/RPI_PICO_W/ (arquivo `.uf2`)
  - Pico comum: https://micropython.org/download/RPI_PICO/
- Com a placa **desconectada**, segure o botão **BOOTSEL**.
- Conecte o cabo USB ainda segurando, e solte depois que aparecer um "pen drive" novo no computador.
- Arraste o arquivo `.uf2` para esse drive. A placa reinicia sozinha.

> Se a placa já está programada em MicroPython, pode pular este passo.

### 3. Configurar a Thonny (o passo que mais confunde)
`Ferramentas > Opções > Interpretador` → escolha **MicroPython (Raspberry Pi Pico)** e a porta COM da placa.

Ou clique no texto do canto **inferior direito** da Thonny (ex.: `Python 3.14`) e troque para **MicroPython (Raspberry Pi Pico)**.

> A opção "salvar na placa" **só aparece** depois que você faz isso. Enquanto a Thonny estiver em "Python local", o `Arquivo > Salvar como…` só oferece o seu computador.

### 4. Copiar os três arquivos para a placa
Na Thonny:
1. Abra `ssd1306.py` → menu `Arquivo > Salvar como…` → escolha **Raspberry Pi Pico** → salve com o nome `ssd1306.py`.
2. Abra `jogo.py` → `Arquivo > Salvar como…` → **Raspberry Pi Pico** → salve com o nome **`jogo.py`**.
3. Abra `main.py` → `Arquivo > Salvar como…` → **Raspberry Pi Pico** → salve com o nome **`main.py`**.
4. Aperte o botão verde **Run** (ou o reset da placa).

> No Shell deve aparecer `carregando o jogo... parte 1`, `parte 2`... até `jogo carregado!` — é o carregador trabalhando.

> **Sempre rode pelo `main.py`** (ou apenas reinicie a placa). Rodar o `jogo.py` direto compila tudo de uma vez e pode dar MemoryError de novo.

A partir daí, sempre que ligar a placa (inclusive na bateria) o Creator começa a rodar sozinho.

### 5. Calibrar o joystick (só na primeira vez)

Na primeira vez que o jogo roda, o display mostra:

```
EMPURRE O
JOYSTICK PARA
A DIREITA
E SEGURE
```

1. Empurre o joystick **para a direita** e segure até ouvir um apito.
2. Solte e espere aparecer **AGORA PARA CIMA**.
3. Empurre **para cima** e segure até o segundo apito.
4. Pronto: aparece **PRONTO!** e você pode testar mexendo o joystick.

O jogo descobre sozinho qual eixo é qual e em que sentido cada um está, então funciona mesmo que a sua placa tenha o joystick ligado ao contrário. A calibração fica salva no arquivo `joy.json` da placa.

> Para calibrar de novo a qualquer momento: desligue a placa, segure o **botão do joystick** (o clique dele) e ligue. O assistente aparece outra vez.

---

## Controles

### No menu (OLED)

| Ação | O que faz |
|---|---|
| **Joystick ↑ / ↓** | Escolhe a opção do menu |
| **Botão A** ou **botão do joystick** | Confirma a opção escolhida |
| **Botão B** | Atalho: abre a tela BRINCAR (cobrinha / Tetris) |
| **Segurar B por 2 s** | Recomeçar, quando ele morre |

As opções do menu são **LOJA**, **INVENT.**, **PERSONAG**, **CARINHO**, **CRONOM.**, **BRINCAR** e **DORMIR**. Quando ele está dormindo, aparece só **ACORDAR**.

> **Dica:** fique **1 segundo parado** em um item do menu e o **desenho dele aparece na matriz de LEDs, colorido e pulsando** (o biscoito da loja, a caixinha do inventário, o reloginho, o coração, o sol, etc.). O desenho some sozinho depois de **2 segundos** e o pet volta.

> **Nos submenus** (loja, inventário, PERSONAG e BRINCAR) o desenho da opção destacada aparece **na hora** e **fica na matriz enquanto ela estiver selecionada** — sem esperar e sem sumir. Na loja e no inventário aparece a comida destacada; no BRINCAR aparece a cobrinha ou o Tetris; e no PERSONAG aparece o **rosto do personagem destacado, com as cores dele**, para você ver antes de escolher!

### Escolha de Personagens
No menu, selecione **PERSONAG** para trocar de bichinho a qualquer momento:
- **CREATOR**: Cachorro roxo de orelhas azuis
- **GATO**: Gatinho laranja de orelhas pontudas
- **COELHO**: Coelhinho branco de orelhas longas
- **ALIEN**: Alienígena verde com antenas

O personagem escolhido fica salvo na placa (`tama.json`). Cada um tem suas cores exclusivas na matriz e no jogo da cobrinha!

A lista mostra **3 opções por vez**. As setinhas `^` e `v` no canto direito indicam que tem mais opções para cima ou para baixo.

### Na loja

A loja tem **3 categorias** (abas): **COMIDA**, **COLEIRA** e **CAIXA**.

| Ação | O que faz |
|---|---|
| **Joystick ← / →** | Troca a categoria |
| **Joystick ↑ / ↓** | Escolhe o item |
| **Botão A** ou **botão do joystick** | Compra |
| **Botão B** | Volta pro menu |

Você **começa com 10 moedas**. Se não tiver moedas suficientes, aparece **FALTA MOEDA** e nada é comprado.

**Aba COMIDA:** ao comprar, aparece **GUARDADO!** — a comida fica no **INVENT.** para você dar ao Creator quando quiser.

| Comida | Preço | Efeito principal |
|---|---|---|
| **RACAO** | 2 moedas | comida +25 e energia +2 |
| **BISCOITO** | 3 moedas | alegria +10 |
| **OSSO** | 4 moedas | alegria +15 |
| **FRUTA** | 5 moedas | comida +20 e energia +8 |
| **SORVETE** | 6 moedas | alegria +20 |
| **BOLO** | 8 moedas | comida +30 (mas tira um pouco de energia) |

**Aba COLEIRA:** cada coleira tem uma **raridade**, mostrada atrás do nome no OLED:

| Raridade | Como aparece | Coleiras |
|---|---|---|
| **comum** | texto normal | SIMPLES, AZUL, VERDE |
| **raro** | fundo cheio (nome invertido) | LACO, ESTRELA |
| **epico** | moldura | FANTASMA, NEON |
| **lendario** | fundo cheio com moldura | DRAGAO, COROA |

> As coleiras **FANTASMA, NEON, DRAGAO e COROA** não estão à venda: elas só saem dentro da **caixa misteriosa**! Na matriz de LEDs, o ícone delas tem **brilhos** para diferenciar das compradas na loja.

**Aba CAIXA:** a **caixa misteriosa** custa **12 moedas** e sorteia uma das 4 coleiras exclusivas. Se sair uma coleira repetida, você recebe **metade das moedas de volta** (`REPETIDA! +6`). Coleira nova ganha festa na matriz!

> Todas as comidas e coleiras são compradas com moedas. Ganhe moedas jogando a cobrinha, o Tetris ou fazendo carinho!

Cada comida tem um **desenho próprio** (um biscoito, um osso, uma maçã, um sorvete, um bolo e uma tigela de ração). O desenho aparece:
- **na matriz 5x5**, quando o Creator come;
- **pequenininho na loja**, ao lado do nome de cada comida.

### No inventário (INVENT.)

Tem **2 categorias** (troque com **← / →**): **COMIDA** e **COLEIRA**.

**Na aba COMIDA** ficam as comidas compradas, cada uma com o desenho e a quantidade (`x3`):

| Ação | O que faz |
|---|---|
| **Joystick ↑ / ↓** | Escolhe a comida guardada |
| **Botão A** ou **botão do joystick** | Dá a comida na hora (gasta 1) |
| **Botão B** | Volta pro menu |

**Na aba COLEIRA** ficam as coleiras que você tem (as de caixa misteriosa também aparecem aqui). Aperte **A** para **equipar** — a coleira aparece **no pescoço do Creator na matriz de LEDs**, com a plaquinha dourada! Aperte **A** de novo na coleira que está em uso (marcada com `>`) para tirar.

Se uma aba estiver vazia, aparece **VAZIO! COMPRE NA LOJA**. O desenho do item destacado também aparece colorido na matriz enquanto você navega.

### No carinho

Escolha **CARINHO** e **mexa o joystick em círculos** por 6 segundos. Cada mudança de direção aumenta a alegria e faz um som.

- Se mexer pelo menos 4 vezes, ganha **+1 moeda**.
- Essa moeda tem uma **espera de 1 minuto** — assim não dá para ficar repetindo sem parar.
- O **botão B** para o carinho antes da hora.

### No cronômetro

| Ação | O que faz |
|---|---|
| **Botão A** | Inicia / pausa |
| **Botão do joystick** | Zera o cronômetro |
| **Botão B** | Volta pro menu |

Ele **pausa** quando você sai da tela e continua de onde parou quando você volta. O reloginho na matriz tem **fundo branco e borda vermelha**, e o ponteiro (azul escuro) anda enquanto está contando.

### No jogo da cobrinha

| Ação | O que faz |
|---|---|
| **Joystick** | Move a cobra (não pode voltar pra trás) |
| **Botão B** | Sai do jogo e volta pro menu |

A cobra **espera o seu primeiro comando**: ela só começa a andar depois que você mexe o joystick. O primeiro toque também escolhe para onde ela vai.

O placar e o recorde aparecem no OLED. Cada maçã vale **+3 de alegria** e **+1 moeda** para o Creator; fazer **PERFEITO!** (ocupar a matriz toda) vale **+10 de alegria**. Bater o recorde também dá **+5 moedas** de bônus.

### No Tetris

O Tetris roda **no display OLED** (campo de 10 colunas x 16 linhas), e a **matriz de LEDs mostra a próxima peça** colorida — no fim do jogo ela pisca em vermelho.

| Ação | O que faz |
|---|---|
| **Joystick ← / →** | Move a peça para o lado |
| **Joystick ↑** ou **Botão A** | Gira a peça |
| **Joystick ↓** | Desce a peça mais rápido (um degrau por toque) |
| **Botão do joystick** | Queda rápida: derruba a peça na hora |
| **Botão B** | Sai do jogo e volta pro menu |

O painel da direita mostra **P** (pontos), **L** (linhas), **N** (nível) e a **PROX**ima peça. A cada 8 linhas o nível sobe e as peças caem mais rápido.

Pontuação:

| Linhas de uma vez | Pontos | Moedas |
|---|---|---|
| 1 | +10 | +1 |
| 2 | +30 | +2 |
| 3 | +50 | +3 |
| 4 (TETRIS!) | +100 | +4 |

Bater o recorde do Tetris dá **+5 moedas** de bônus. O recorde do Tetris fica salvo na placa junto com o do jogo da cobrinha.

> Dá para escolher o jogo no menu **BRINCAR** (com o joystick) ou apertando o botão **B** direto.

### Barrinhas do OLED

- **C** = comida
- **A** = alegria
- **E** = energia
- **M** = moedas (no canto direito do topo)

---

## Como ele se comporta

- A comida cai devagar, a alegria também, e a energia mais devagar ainda. Com os valores padrão, ele precisa de atenção a cada **5 a 8 minutos**.
- Se você deixar tudo zerar, ele morre (olhos de X, LED vermelho). Aí é só segurar B por 2 segundos.
- Dormir recupera energia rápido e o mantém vivo por mais tempo.
- Ele salva o estado, as **moedas**, o **inventário** (comidas e coleiras), a **coleira que ele está usando** e os recordes dos dois jogos (cobrinha e Tetris) a cada 20 segundos (e também na hora de comprar comida, limpar linhas ou ganhar moeda de carinho). Para começar um Creator novo do zero, apague o arquivo `tama.json` da placa. As moedas também começam de novo.
- A calibração do joystick fica em `joy.json` (criado na primeira vez). Se apagar esse arquivo, o jogo pede a calibração de novo no próximo boot.
- **Ele fica com fome enquanto você joga** — se quiser uma pausa, coloque ele pra dormir antes.
- As moedas **continuam** quando ele morre e renasce: você não perde a loja.
- O carinho enche a alegria rápido, mas a moeda do carinho só aparece **uma vez por minuto**.
- A comida da loja tem efeitos diferentes. Se o Creator já estiver cheio, a comida extra não passa de 100 — mas a alegria e a energia ainda podem subir.

---

## Personalizar o Creator

Tudo o que dá para mexer está no começo do `jogo.py`, com comentários:

### Cores (cada número é 0 a 255: vermelho, verde, azul)

```python
COR_CORPO  = (55, 0, 85)      # roxo
COR_ORELHA = (0, 25, 115)     # azul
COR_OLHO   = (110, 110, 135)  # branquinho
COR_NARIZ  = (10, 0, 16)      # quase preto
COR_LINGUA = (140, 0, 50)     # rosa
```

Quer um cachorro verde de orelhas amarelas? `COR_CORPO = (0, 90, 0)` e `COR_ORELHA = (120, 100, 0)`.

### Formato do rosto

Logo abaixo das cores, dentro de `pet_celulas()`, o rosto é desenhado com letras:

```
B P P P B     B = orelha (azul)     . = LED apagado
P P P P P     P = corpo (roxo)
P W P W P     W = olho
P P N P P     N = nariz / boca
. P P P .     L = lingua (rosa)
```

Cada linha tem 5 posições, separadas por espaço. É só trocar as letras (por exemplo, colocar `B` na última linha para fazer uma barba azul).

### Outros ajustes

- **Velocidade da fome/vida**: na função `atualizar()` (números `0.22`, `0.12`, `0.07`). Diminua para o Creator durar mais.
- **Velocidade da cobrinha**: na função `atualiza_jogo()` (`380 - pontos * 18`, com mínimo `190`). Aumente para ficar mais fácil.
- **Sons**: função `beep(frequencia, duracao_ms)`.
- **Sensibilidade do joystick**: variável `JOY_LIMITE` (padrão `14000`). Diminua para ele reagir a toques mais leves; aumente se ele se mexer sozinho.
- **Direções só no jogo**: se o menu está certo mas a cobra anda ao contrário, use `JOGO_Y_INVERTIDO` (cima/baixo) e/ou `JOGO_X_INVERTIDO` (esquerda/direita). Esses dois ajustes **não mudam o menu**.
- **Moedas iniciais**: variável `MOEDAS_INICIAIS` (padrão `10`), no começo do arquivo.
- **Comidas da loja**: lista `COMIDAS`, também no começo. Cada linha tem `nome`, `preco`, `fome`, `feliz` e `energia`. Para criar uma comida nova, copie uma linha e mude os valores. Para tirar uma, apague a linha.
- **Coleiras**: lista `COLEIRAS`. Cada linha tem `nome`, `preco`, `raridade` (`comum`, `raro`, `epico` ou `lendario`), `cor` (a cor da coleira na matriz) e `onde` (`loja` para vender na loja ou `caixa` para só sair na caixa misteriosa). Para criar uma coleira nova, copie uma linha e mude os valores.
- **Preço da caixa misteriosa**: variável `PRECO_CAIXA` (padrão `12`).
- **Duração do carinho**: `6000` (6 segundos) dentro de `abrir_carinho()`.
- **Espera da moeda do carinho**: `60000` (1 minuto) dentro de `finalizar_carinho()`.
- **BitDogLab v7**: o display muda para SDA=GP2 e SCL=GP3. O programa já testa esses pinos sozinho, mas você pode trocar `PIN_SDA`/`PIN_SCL` no topo.

### Pinagem usada (v6)

| Periférico | Pino |
|---|---|
| Display OLED (SDA / SCL) | GP14 / GP15 |
| Botão A / Botão B | GP5 / GP6 |
| Botão do joystick | GP22 |
| Joystick X / Y (analógico) | GP26 / GP27 |
| Buzzer | GP21 |
| Matriz 5x5 | GP7 |
| LED RGB (R / G / B) | GP13 / GP11 / GP12 |

---

## Problemas comuns

**MemoryError: memory allocation failed**
- Confira se os **três arquivos** estão na placa: `main.py`, `jogo.py` e `ssd1306.py`. O jogo roda pelo carregador (`main.py`), que executa o código em pedaços e gasta pouca memória.
- Rode sempre o **main.py** (Run nele, ou reinicie a placa). Rodar o `jogo.py` direto compila tudo de uma vez e pode dar MemoryError de novo.
- Ao gravar o MicroPython de novo (BOOTSEL), **todos os arquivos da placa são apagados** — copie os três de novo depois.

**A matriz mostra o Creator de cabeça pra baixo**
- Troque `MATRIZ_INVERTIDA = False` para `True` no topo do arquivo.

**O jogo da cobrinha não abre / trava em "VAMOS JOGAR!"**
- Era um erro no código (`COR_MACA` não estava definido), já corrigido nesta versão. Copie o arquivo `jogo.py` atualizado para a placa e reinicie.
- Se travar de novo em qualquer tela, olhe o **Shell da Thonny**: a última linha mostra o erro (ex.: `NameError: name 'X' is not defined`). Reiniciar a placa volta ao menu.

**O menu funciona, mas no jogo a cobra vai para o lado errado**
- No topo do arquivo, troque para `True` o ajuste da direção errada:
  - `JOGO_Y_INVERTIDO = True` → se cima/baixo estão trocados;
  - `JOGO_X_INVERTIDO = True` → se esquerda/direita estão trocados;
  - os dois `True` → se tudo está ao contrário.
- Esses ajustes valem **só no jogo**: o menu continua igual, sem precisar recalibrar.
- Se o Creator também estiver de cabeça pra baixo na matriz, o ajuste certo é `MATRIZ_INVERTIDA = True` (conserta o desenho e o cima/baixo do jogo de uma vez).

**No Tetris os lados ficam trocados**
- O Tetris tem ajustes próprios, separados dos da cobrinha (porque ele roda no OLED, que não tem o espelhamento da matriz):
  - `TETRIS_X_INVERTIDO = True` → se esquerda/direita estiverem trocados;
  - `TETRIS_Y_INVERTIDO = True` → se girar (cima) e descer (baixo) estiverem trocados.
- No arquivo já vem `False`, que é o certo para a maioria das placas.

**A loja diz FALTA MOEDA**
- Não é erro: você ainda não tem moedas suficientes. Pegue maçãs na cobrinha (1 moeda cada), bata o recorde (+5) ou faça carinho (+1 por minuto).
- O saldo aparece como `M10` no canto direito do topo do menu.

**O carinho não deu moeda**
- Você precisa mexer o joystick pelo menos **4 vezes** durante os 6 segundos.
- A moeda do carinho tem **espera de 1 minuto**. Nesse intervalo ele ainda ganha alegria, mas não ganha outra moeda.

**O cronômetro não sai do zero**
- Aperte o **botão A** para iniciar. O **botão do joystick** zera, e o **B** volta ao menu.

**O joystick não anda nem no menu**
- Rode a calibração de novo: desligue a placa, segure o **botão do joystick** e ligue. Faça os passos da tela com calma (empurre até o fim e segure).
- Se não aparecer o assistente, apague o arquivo `joy.json` da placa e ligue de novo.
- Ao ligar, o Shell mostra `Joystick: centro X=... Y=...`. Se os valores estiverem muito longe de 32768 (ex.: 100 ou 65000), você estava segurando o joystick na hora de ligar — solte e ligue de novo.

**A matriz não acende**
- Veja no Shell se apareceu `Matriz de LEDs desligada: ...`. Se sim, o firmware gravado não é o oficial do MicroPython (o driver `neopixel` já vem nele).
- **Não copie** o `neopixel.py` do repositório da BitDogLab para a placa: aquele arquivo é um exemplo de uso, não o driver, e vai dar conflito.

**Tela preta ou "display não encontrado"**
- Falta o `ssd1306.py` na placa, ou ele foi salvo com outro nome.
- Cabo USB ruim (só carrega, não transmite dados) — troque o cabo.
- Se for v7, confira SDA=GP2 / SCL=GP3.

**LED RGB fica aceso quando devia apagar (ou vice-versa)**
- Troque `LED_INVERTIDO` para `False`.

**Buzzer sem som**
- Confira se o buzzer é o passivo (o programa usa PWM em 2,7 kHz). Aumente o `volume` na função `beep`.

**Erro `ImportError: no module named 'ssd1306'`**
- O `ssd1306.py` não está na placa, ou está dentro de uma pasta em vez da raiz.

---

## Créditos

- Feito com ajuda de IA (GLM, no editor OpenCode) — código e documentação.
- Ideias, testes e todos os apertos de botão: Pedro 🐶
- Para a placa educacional **BitDogLab v6** (RP2040).
