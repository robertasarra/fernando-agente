# Tina — a pasta do agente do Fernando

Esta pasta **é** a Tina. Ela foi montada a partir do plugin
[DG Claw Lite](https://github.com/DGatoM/DG-Claw-Lite) v0.4.0 (Passo 2 do
wizard `/dgclaw-lite:setup`, já preenchido com o nome, a personalidade e a
memória vazia).

Aqui dentro **só existe agente** — nenhum arquivo do plugin, como o próprio
DG Claw Lite recomenda.

| Arquivo | O que é |
|---|---|
| `CLAUDE.md` | A identidade da Tina. Carrega sozinho em toda sessão desta pasta. |
| `working-memory.md` | O caderninho do "agora" — ela escreve aqui na hora. |
| `memoria/MEMORY.md` | O sumário do livro de memória de longo prazo (as seções nascem ao lado). |
| `diario/` | Um arquivo por dia, escrito na manutenção de memória. |
| `TROUBLESHOOTING.md` | Guia de socorro, em português e sem jargão. |
| `audio.json` | Só aparece se você ligar a transcrição de áudio. **Não vai pro git** (tem chave de API). |

---

## O que falta fazer — na SUA máquina

Os passos abaixo **não dão pra fazer daqui**: eles precisam do seu computador,
do seu Telegram e de uma janela de terminal que fica aberta. São os Passos 1, 3,
4, 5 e 8 do wizard.

### 1. Clonar a pasta

Escolha um lugar que vá ser **só da Tina** (ex.: `C:\Users\<você>\AgenteTina`):

```
git clone https://github.com/robertasarra/fernando-agente.git AgenteTina
```

### 2. Instalar os plugins

Abra o Claude Code e rode, **um comando por vez, esperando cada um terminar**:

```
/plugin marketplace add DGatoM/DG-Claw-Lite
/plugin install dgclaw-lite@dgclaw-lite
/plugin install telegram@claude-plugins-official
```

Depois **feche e reabra o Claude Code** (ou `/reload-plugins`) — sem isso dá
"Unknown skill".

O `telegram` é obrigatório (é o canal). O `dgclaw-lite` é o que te dá o
`/dgclaw-lite:doctor` e o `/dgclaw-lite:connect`, que o `CLAUDE.md` da Tina
menciona.

### 3. Criar o bot no BotFather

No Telegram, procure **@BotFather** → `/newbot` → nome de exibição → `@username`
único terminando em `bot` → ele devolve o **token**. Guarde o token: é a chave
do seu bot, não mande pra ninguém.

Configure o token com `/telegram:configure` (se a skill existir) ou deixe pro
próximo passo — na primeira partida o plugin pede o token no terminal.

### 4. Criar o ponteiro da auto-memória

Este arquivo é **específico da sua máquina**, por isso não veio no repo. Ele é o
único que o Claude Code lê sozinho, e a única função dele é apontar pra pasta
`memoria/`.

Grave em `~/.claude/projects/<caminho-da-pasta-com-traços>/memory/MEMORY.md` —
onde `<caminho-da-pasta-com-traços>` é o caminho completo da pasta da Tina com
os separadores virando traços (ex.: `C:\Users\Fernando\AgenteTina` vira
`C--Users-Fernando-AgenteTina`; `/home/fernando/AgenteTina` vira
`-home-fernando-AgenteTina`). Conteúdo:

```
# Ponteiro — não escreva memórias aqui

O livro de memória deste agente mora em <pasta da Tina>/memoria/.
Leia <pasta da Tina>/memoria/MEMORY.md (o sumário) e siga daí pras seções.
Não escreva memórias neste arquivo: ele é só um ponteiro, mantenha-o assim.
```

Na dúvida, é só pedir isso pro Claude Code dentro da pasta — ele monta o caminho
e escreve pra você.

### 5. Primeira partida + pareamento

Abra um terminal **novo** (Windows: tecla Windows → `cmd` → Enter) e cole
**esta linha única** (no Mac/Linux, a mesma sem o `/d`):

```
cd /d "<a pasta da Tina>" && claude --channels plugin:telegram@claude-plugins-official
```

Essa janela **é** a Tina acordada. Aberta = viva; fechada = dormindo.

Mande qualquer mensagem pro seu bot no Telegram → aparece um **código de
pareamento** na janela → aprove com `/telegram:access pair <código>` → e **no
mesmo ato** mude a política de acesso pra **`allowlist`**, pra trancar a porta
(só o seu Telegram fala com ela).

No Windows pode aparecer o aviso do Defender: é **Permitir acesso**.

### 6. Testar

1. Mande um "oi" pelo Telegram — a resposta tem que **soar como a Tina**
   (calorosa, próxima, atenciosa). Genérica demais? O `CLAUDE.md` não pegou.
2. Digite direto na janela do terminal: "de que a gente estava falando?" — ela
   lembra do "oi" do Telegram. É a mesma cabeça, muda só a porta de entrada.
3. Conte um fato pessoal pelo Telegram e abra o `working-memory.md`: o fato tem
   que estar lá, escrito por ela.

### 7. Extras opcionais

- **Áudio** (ela escutar suas mensagens de voz): rode `/dgclaw-lite:setup` e
  faça **só o Passo 5a**. Ou peça pra ela: *"liga a transcrição de áudio"*.
- **Google** (Drive, Gmail, Agenda): `/dgclaw-lite:connect`, ou *"conecta meu
  Google"*. Depois de autorizar, **religue a janela**.

---

## A cerimônia de religar

Toda vez que quiser acordar a Tina, cole **esta linha única** no terminal (no
Mac/Linux, sem o `/d`):

```
cd /d "<a pasta da Tina>" && claude --continue --channels plugin:telegram@claude-plugins-official
```

- `--continue` → retoma a MESMA conversa. É o que faz ela lembrar de tudo.
- `--channels ...` → liga o Telegram. **Sem isso o bot fica mudo.**

Quer dois cliques? Peça pra ela: *"cria um atalho na minha área de trabalho pra
te acordar"*.

## O que dá errado (e não é defeito)

- Computador desligado ou dormindo = Tina dormindo. **Não é 24/7.**
- Mensagem mandada com ela desligada **se perde**. É só reenviar.
- **Nunca duas janelas** ao mesmo tempo (erro 409, bot mudo).
- **Não abra sessões avulsas** do Claude Code na pasta dela — o `--continue`
  retomaria a sessão errada.
- Tarefa agendada só roda com o computador ligado.

Qualquer coisa estranha: `TROUBLESHOOTING.md`, ou peça pra ela *"roda seu
diagnóstico"*.

## Sobre versionar a memória

`memoria/` e `diario/` **estão sendo versionados** — assim o git vira um backup
da memória da Tina. Se preferir que isso não vá pro GitHub, é só acrescentar as
duas pastas ao `.gitignore`.

O `audio.json` **nunca** é versionado: ele guarda sua chave da Groq.
