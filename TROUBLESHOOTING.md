# Socorro — quando a Tina não responde

> Guia rápido pra você mesmo resolver, sem precisar de ninguém técnico.
> Regra de ouro: quase tudo se resolve FECHANDO a janela da Tina e abrindo
> ela de novo com o comando de sempre. A conversa NÃO se perde.

O comando de sempre (o que acorda a Tina) — é **uma linha só**, colada de
uma vez. No Windows, abra o **Prompt de Comando** (aperte a tecla Windows,
digite `cmd`, Enter):

    cd /d "<a pasta da Tina>" && claude --continue --channels plugin:telegram@claude-plugins-official

No Mac/Linux, é a mesma linha sem o `/d`:

    cd "<a pasta da Tina>" && claude --continue --channels plugin:telegram@claude-plugins-official

---

## 1. O bot ficou mudo no Telegram

Cheque nesta ordem:

**A janela da Tina está aberta?**
A Tina vive dentro daquela janela preta do terminal. Fechou a janela = bot
mudo. O computador dormiu ou desligou = bot mudo. Abra a janela de novo com o
comando de sempre.

**Você rodou o comando COM o `--channels`?**
Este pedaço aqui:

    --channels plugin:telegram@claude-plugins-official

Sem ele, o Claude Code abre normalmente — mas o Telegram **não liga**. Fica
tudo parecendo certo e o bot mudo. Feche a janela e rode o comando completo.

## 2. "Já tentei e ela continua muda" (erro 409)

Isso quase sempre é **duas janelas abertas ao mesmo tempo**. Duas Tinas
brigando pelo mesmo bot = nenhuma das duas responde.

Feche **TODAS** as janelas de terminal que estiverem abertas e abra **UMA** só,
com o comando de sempre.

## 3. Ficou muda depois de reiniciar o computador, e aparece um aviso tipo "1 setup issue: MCP"

É um probleminha conhecido: fica um arquivo de "cache" travado e o Telegram é
pulado ao ligar. Conserto (uma linha):

- **Mac/Linux** — no terminal:

      rm ~/.claude/mcp-needs-auth-cache.json

- **Windows** — apague o arquivo:

      C:\Users\<seu nome>\.claude\mcp-needs-auth-cache.json

  (dá pra apagar pelo Explorador de Arquivos mesmo — cole esse caminho na
  barra de endereço, achou o arquivo, delete.)

Depois é só abrir a Tina de novo com o comando de sempre.

## 4. "Ela esqueceu do que a gente falou"

**Você religou com `--continue`?** É esse pedacinho do comando que faz ela
retomar a MESMA conversa. Sem ele, a Tina começa uma conversa nova e
parece que perdeu a memória.

Se religou certo e mesmo assim ela parece perdida, é só pedir pra ela, no
Telegram: *"dá uma olhada no seu working-memory antes de responder"*. Ela lê o
caderninho de memória dela e volta ao normal.

## 5. "Mandei mensagem e ela nunca respondeu"

Se a Tina estava desligada (janela fechada / computador desligado) na hora
em que você mandou, a mensagem **se perde** — não existe fila de espera. É
normal e não quebrou nada.

Acorde ela com o comando de sempre e **mande a mensagem de novo**.

## 6. Windows: apareceu um aviso do Defender/firewall

Clique em **Permitir acesso**. Sem isso, a Tina não consegue falar com o
Telegram.

## 7. A rotina diária dela parou de chegar

A Tina agenda as rotinas em corrente: cada rodada faz o trabalho e marca a
próxima. Se o computador estava desligado na hora, o elo seguinte não foi
criado — e a corrente parou. Não quebrou nada: é só falar com ela e pedir *"a
rotina de X parou, remarca pra mim"*. Ela recria o próximo elo na hora.

## 8. Ela avisou que ia "organizar a cabeça"

Normal! De tempos em tempos ela resume a conversa pra caber mais coisa na
memória. Some por alguns segundos e volta lembrando do que importa. Não precisa
fazer nada.

## 9. Mandei um áudio e ela não entendeu (ou disse que não escuta)

Só vale se você ligou a transcrição no setup. Abra o arquivo `audio.json`, na
pasta da Tina, e veja o que está escrito em `provider`:

- **`"groq"`** — a chave (`groq_api_key`) pode ter sido apagada ou revogada.
  Crie outra em **console.groq.com/keys** (leva 30 segundos, é grátis) e peça
  pra Tina: *"troca minha chave de áudio, é essa aqui: gsk_..."*.
- **`"local"`** — confira se o `transcrever.py` ainda está na pasta.
- **`"off"`** — está desligado mesmo. Peça: *"liga a transcrição de áudio"*.

Enquanto isso ela continua respondendo tudo por texto, normalmente.

## 10. Conectei o Google e ela diz que não vê meu Gmail/Agenda/Drive

Quase sempre é só isto: **as conexões só entram quando a janela é aberta de
novo**. Feche a janela da Tina e abra com o comando de sempre. Se ainda
assim ela não enxergar, rode `/dgclaw-lite:connect` na janela dela e confira, no
`/mcp`, se as conexões do Google aparecem como conectadas.

## Nada disso resolveu

Peça um diagnóstico pra própria Tina — pelo Telegram ou digitando na janela
dela:

    roda seu diagnóstico

(na janela também vale o comando `/dgclaw-lite:doctor`)

Ela faz um check-up completo: confere se os arquivos dela estão inteiros, mede e
arruma a memória bagunçada — perguntando antes de mudar qualquer coisa — e no
fim salva um arquivo `diagnostico-<data>.md` na pasta dela.

Esse arquivo tem **só dados técnicos**: nenhuma memória, nenhum nome, nenhum
fato seu, nenhum pedaço de conversa. Pode abrir e conferir antes de mandar. Se
ainda precisar de ajuda, é só enviar esse arquivo pra quem te deu o plugin.
