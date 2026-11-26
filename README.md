# heygenmcp

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Skills de **vêÂ­deo de avatar falante no HeyGen** para o Claude Code. Roteiro de texto ê¢â â MP4, entregue no Telegram. Um comando, sem dependêÂªncias (Node 18+ nativo).

Duas skills geram o vêÂ­deo ê¢â¬â a diferenêÂ§a entre elas êÂ© **qual cofre paga**:

| Skill | O que faz | Cofre que gasta |
|---|---|---|
| `heygen-cli` | O motor: roteiro ê¢â â MP4 via API v2/v3. Lista vozes, avatares e looks; mede o custo real. | pool de **API** (Pay-As-You-Go) |
| `heygen-mcp` | Mesma geraêÂ§êÂ£o, via MCP remoto (OAuth). | crêÂ©ditos da **assinatura** |

O HeyGen tem dois cofres separados que nêÂ£o se cruzam: gastar API nêÂ£o consome a assinatura, e vice-versa. Escolha a skill pelo cofre que vocêÂª quer queimar.

Este repo êÂ© **sêÂ³ o operacional**: nenhum dado de conta, nenhum ID, nenhum look. A camada pessoal ê¢â¬â qual avatar êÂ© seu, quais looks existem, qual voz êÂ© a sua ê¢â¬â mora **fora daqui**, em config local e, se vocêÂª quiser, numa skill prêÂ³pria num repo privado seu (veja [Camada pessoal](#camada-pessoal-fica-fora-deste-repo)).

## Instalar

Requer **Node 18+** (fetch/FormData/Blob nativos ê¢â¬â zero `npm install`).

As skills precisam estar visêÂ­veis em `~/.claude/skills/`. Symlink, assim editar aqui jêÂ¡ vale na hora:

```bash
git clone git@github.com:linnoff88-dev/heygenmcp.git ~/projetos/heygenmcp
cd ~/projetos/heygenmcp
for s in heygen-cli heygen-mcp; do
  ln -s "$PWD/skills/$s" ~/.claude/skills/$s
done
```

Depois configure a API key e os IDs (prêÂ³xima seêÂ§êÂ£o). Teste sem gastar nada:

```bash
node skills/heygen-cli/scripts/heygen.mjs --text "teste" --dry-run
```

## ConfiguraêÂ§êÂ£o ê¢â¬â fora deste repo, de propêÂ³sito

Nada de segredo mora aqui. O cêÂ³digo sêÂ³ conhece **slugs** (`escritorio`, `estudio`); os identificadores reais vivem em dois arquivos locais que nenhum repo alcanêÂ§a:

**1. `~/.config/heygen/.env`** ê¢â¬â copie do [`.env.example`](.env.example) e preencha:

```bash
cp .env.example ~/.config/heygen/.env && chmod 600 ~/.config/heygen/.env
```

SêÂ³ `HEYGEN_API_KEY` êÂ© obrigatêÂ³ria. `HEYGEN_AVATAR_ID`/`HEYGEN_VOICE_ID` sêÂ£o o default de quem nêÂ£o usa looks; `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` ligam a entrega no bot ê¢â¬â sem eles o vêÂ­deo sêÂ³ êÂ© salvo local.

**2. `~/.config/heygen/looks.json`** (permissêÂ£o `600`) ê¢â¬â opcional, e o coraêÂ§êÂ£o da parte pessoal: o mapa `slug ê¢â â avatar`.

```json
{
  "default": "escritorio",
  "looks": {
    "escritorio": {
      "id": "<avatar_id>",
      "voice": "<voice_id opcional ê¢â¬â fixa a voz deste look>",
      "desc": "de camisa, mesa de escritêÂ³rio",
      "type": "digital_twin",
      "orient": "landscape"
    }
  },
  "env_path": "/caminho/opcional/para/outro/.env",
  "out_dir": "/caminho/opcional/de/saida",
  "env_names": { "voice": "MEU_NOME_DE_VAR" }
}
```

| Chave | Para quêÂª |
|---|---|
| `looks` | mapa `slug ê¢â â { id, voice?, desc?, type?, orient? }` |
| `default` | slug usado quando vocêÂª nêÂ£o passa `--look`/`--avatar` |
| `env_path` | usar um `.env` que jêÂ¡ existe em outro lugar, em vez de `~/.config/heygen/.env` |
| `out_dir` | base de saêÂ­da (default: `~/heygen-output`) |
| `env_names` | **nomes** (nêÂ£o valores) das variêÂ¡veis, se seu `.env` jêÂ¡ usa outra convenêÂ§êÂ£o |

`env_names` existe para encaixar num setup que jêÂ¡ existe sem renomear nada: se seu `.env` chama a voz de `HEYGEN_VOICE_ID_FULANO`, mapeie aqui. As chaves aceitas sêÂ£o `api_key`, `avatar`, `voice`, `tg_token`, `tg_chat`.

O campo `voice` do look existe por um motivo concreto: um avatar que **nêÂ£o** êÂ© o seu clone nêÂ£o pode herdar a voz clonada dele. PrecedêÂªncia da voz: **`--voice` explêÂ­cito > voz do look > `.env`**.

Um slug inexistente **aborta** com a lista de slugs vêÂ¡lidos ê¢â¬â nunca cai no default calado. Isso êÂ© deliberado: um look errado sêÂ³ se descobriria depois de pagar o render.

Todos os caminhos aceitam override por env var: `HEYGEN_LOOKS_PATH`, `HEYGEN_ENV_PATH`, `HEYGEN_OUT_DIR`.

## Camada pessoal: fica fora deste repo

**Por que essa separaêÂ§êÂ£o êÂ© regra dura:** repo privado vira pêÂºblico, e o histêÂ³rico do git nêÂ£o esquece. Um ID commitado uma vez fica lêÂ¡ para sempre, mesmo apagado no commit seguinte. Por isso, nunca entram aqui: `avatar_id`, `voice_id`, API key, token de bot ê¢â¬â nem em SKILL.md, nem em README, guia, commit ou issue.

O mesmo vale para o que **nêÂ£o êÂ© credencial mas êÂ© seu**: os nomes e descriêÂ§êÂµes dos seus looks, o caminho do seu `.env`, o seu pipeline de entrega. Isso nêÂ£o êÂ© cêÂ³digo compartilhêÂ¡vel ê¢â¬â êÂ© dado pessoal. O lugar dele êÂ© o `looks.json` local e, se vocêÂª quiser uma skill que escolha o look por nome ("o de camisa branca", "o do estêÂºdio"), um **repo privado seu**, que constrêÂ³i por cima destas skills. O `.gitignore` daqui recusa `skills/avatar-*/` como rede de seguranêÂ§a.

## Buscar: vozes, avatares e looks

Antes de gerar, descubra o que existe na conta. Os trêÂªs subcomandos sêÂ£o de leitura e **nêÂ£o gastam crêÂ©ditos**:

```bash
node skills/heygen-cli/scripts/heygen.mjs looks              # slugs locais (nêÂ£o chama a API)
node skills/heygen-cli/scripts/heygen.mjs voices             # todas as vozes da conta
node skills/heygen-cli/scripts/heygen.mjs voices --lang pt   # sêÂ³ portuguêÂªs
node skills/heygen-cli/scripts/heygen.mjs avatars            # seus grupos de avatar
```

- **`looks`** lêÂª sêÂ³ o `looks.json` local: slug, descriêÂ§êÂ£o, tipo, orientaêÂ§êÂ£o, e marca o default.
- **`voices`** imprime `voice_id êÂ· nome êÂ· [idioma/gêÂªnero]`, atêÂ© 60 por vez (avisa quantas sobraram). O `--lang` aceita atalho: `pt`, `pt-br`, `portugues`, `en`, `es` ê¢â¬â o CLI traduz para o formato do HeyGen, que filtra pelo **nome do idioma por extenso** (`Portuguese`), nêÂ£o pelo cêÂ³digo ISO. Por isso `--lang pt` funciona, mas um `pt` cru contra a API nêÂ£o funcionaria.
- **`avatars`** lista os grupos de avatar da conta (id, nome, tipo).

Para descobrir quais engines um avatar aceita, use `--dry-run`: ele consulta `GET /v3/avatars/looks/<id>` e imprime `supported_api_engines`.

## Gerar

```bash
# o bêÂ¡sico ê¢â¬â a fala êÂ© o êÂºnico campo obrigatêÂ³rio
node skills/heygen-cli/scripts/heygen.mjs --text "O trem da IA jêÂ¡ saiu da estaêÂ§êÂ£o."

# roteiro em arquivo, 16:9, sem mandar no bot
node skills/heygen-cli/scripts/heygen.mjs \
  --text-file roteiro.txt --look <slug> --ratio 16:9 --slug minha-campanha --no-send
```

### OpêÂ§êÂµes

| Flag | Default | Para quêÂª |
|---|---|---|
| `--text` / `--text-file` | ê¢â¬â (obrigatêÂ³rio) | a fala do avatar |
| `--look <slug>` | ê¢â¬â | look por nome; resolve o avatar (e a voz, se o look fixar) |
| `--avatar <id>` | look default, ou `HEYGEN_AVATAR_ID` | avatar cru, sem passar pelo `looks.json` |
| `--voice <id>` | voz do look, ou `HEYGEN_VOICE_ID` | trocar a voz |
| `--ratio` | `9:16` | `9:16` Reels êÂ· `16:9` YouTube êÂ· `1:1` êÂ· `4:5` |
| `--res` | `720p` | `720p` êÂ· `1080p` êÂ· `4k` |
| `--locale` | `pt-BR` | idioma da voz ê¢â¬â **mantêÂ©m portuguêÂªs** |
| `--engine` | `avatar_iii` | `avatar_iii` êÂ· `avatar_iv` êÂ· `avatar_v` |
| `--slug` | derivado da fala | nome da pasta de saêÂ­da |
| `--title` | o `<slug>` | têÂ­tulo no dashboard do HeyGen |
| `--out-dir` | `~/heygen-output` (ou `out_dir` do config) | base da saêÂ­da |
| `--no-send` | (envia) | nêÂ£o mandar no bot, sêÂ³ salvar local |
| `--dry-run` | ê¢â¬â | valida key/avatar/voz/engine **sem gerar** (custo 0) |

## Engines: III, IV e V

Na API v3 a engine êÂ© **campo do request** (`engine: { type: "avatar_iii" }`), **nêÂ£o** propriedade do avatar: o mesmo `avatar_id` pode rodar nas trêÂªs, desde que a conta as suporte.

| Engine | Quando |
|---|---|
| `avatar_iii` | **default deste CLI.** Escolha explêÂ­cita, nêÂ£o heranêÂ§a. |
| `avatar_iv` | **o que o HeyGen assume se vocêÂª omitir o campo.** |
| `avatar_v` | a mais recente. |

**Omitir a engine jêÂ¡ êÂ© uma escolha ê¢â¬â e a errada.** O silêÂªncio vira `avatar_iv` sem aviso, com custo e resultado diferentes do que vocêÂª imaginou. Por isso o CLI **sempre** manda a engine explêÂ­cita.

O CLI valida a engine contra `supported_api_engines` do avatar **antes** de gerar e aborta se nêÂ£o for aceita ê¢â¬â falhar de graêÂ§a êÂ© melhor que pagar por um render errado.

Uma ressalva de billing: pela skill `heygen-mcp`, se a tool do MCP nêÂ£o expuser um parêÂ¢metro de engine, **nêÂ£o presuma que o `avatar_iii` foi aplicado** ê¢â¬â o vêÂ­deo sai em Avatar IV. Nesse caso vale usar o `heygen-cli`, que tem `--engine`.

## Custos: meêÂ§a, nêÂ£o estime

**NêÂ£o hêÂ¡ tabela de preêÂ§os neste README de propêÂ³sito** ê¢â¬â preêÂ§o de render varia com engine, resoluêÂ§êÂ£o, duraêÂ§êÂ£o e plano, e um nêÂºmero desatualizado aqui êÂ© pior que nêÂºmero nenhum. O CLI **mede o custo real** em vez de estimar:

1. lêÂª a quota de API **antes** do render (`GET /v2/user/remaining_quota`);
2. lêÂª de novo **depois**;
3. o **delta** êÂ© o custo real, impresso no terminal, na legenda do Telegram e gravado em `resultado.json` (`cost_api_credits`).

Como gastar menos:

- **`--dry-run` antes de todo render novo.** Custo 0. Confere key, avatar, voz e engine ê¢â¬â os quatro erros que sêÂ³ apareceriam depois de pagar.
- **`720p` êÂ© o default** porque êÂ© o mais barato; suba para `1080p`/`4k` sêÂ³ quando o destino exigir.
- `digital_twin` e `photo_avatar` custam diferente. **Leia o custo que o CLI imprime**, nêÂ£o estime pelo tipo.
- A quota de API e os crêÂ©ditos da assinatura sêÂ£o cofres distintos: se um acabar, a skill irmêÂ£ ainda gera.

## Formatos e entrega

O `--ratio` acompanha o destino: `9:16` para Reels/Shorts (default), `16:9` para YouTube, `1:1` e `4:5` para feed.

AtenêÂ§êÂ£o ao enquadramento: um avatar **landscape** funciona em `9:16`, mas foi pensado para `16:9` ê¢â¬â o corte em Reels pode ficar ruim. O subcomando `looks` mostra a orientaêÂ§êÂ£o de cada um; se o corte nêÂ£o fechar, gere em `16:9`.

Terminado o render, o CLI baixa o MP4 e ê¢â¬â se o Telegram estiver configurado ê¢â¬â envia ao bot (`sendVideo`) com uma legenda que declara **como foi feito e quanto custou**: ratio, resoluêÂ§êÂ£o, locale, engine, tamanho do arquivo e o custo medido. Suprima com `--no-send`.

Cada render deixa uma pasta em `<out_dir>/<slug>/`:

| Arquivo | ConteêÂºdo |
|---|---|
| `<slug>.mp4` | o vêÂ­deo |
| `roteiro.txt` | a fala exata usada |
| `resultado.json` | `video_id`, caminho, tamanho, **custo medido**, quota restante, ratio, res, locale |

O envio sêÂ³ acontece se `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID` existirem no `.env`; sem eles, o vêÂ­deo fica salvo local e o CLI diz que o envio foi pulado.

## Legenda: sêÂ³ existe se vocêÂª pedir no estêÂºdio

O `video_status.get` devolve trêÂªs campos de legenda: `video_url` (MP4 **sem**
legenda queimada), `video_url_caption` (o mesmo vêÂ­deo **com** a legenda
queimada) e `caption_url` (a legenda solta). O CLI baixa **sempre o
`video_url`**, o limpo.

**NêÂ£o hêÂ¡ o que escolher no download.** êâ° um `GET` numa URL pronta ê¢â¬â sem
`?estilo=`, `?formato=`, `?idioma=`; e os endpoints de legenda da API
(`v1/video.caption`, `v2/video/caption`, `v1/video.subtitle`, `v1/caption.list`,
`v2/caption_styles`, `v2/video/<id>`) dêÂ£o **404**. Estilo, fonte e posiêÂ§êÂ£o se
decidem **no estêÂºdio, antes de renderizar** ê¢â¬â depois estêÂ£o nos pixels, e sêÂ³
regravando.

Medido em 2026-08-01, nos 25 vêÂ­deos completos mais recentes da conta:
`video_url_caption` nulo e `caption_url` vazio em todos. **NêÂ£o testado:** o que
acontece com a legenda ligada no estêÂºdio.

## PortuguêÂªs êÂ© o ponto de risco

Clones de voz costumam ficar cadastrados como *English* na conta, mesmo quando a pessoa fala portuguêÂªs. Por isso o CLI forêÂ§a `voice_settings.locale = pt-BR` ê¢â¬â **sem isso a pronêÂºncia sai em inglêÂªs**. Confira o primeiro render de ouvido; se a pronêÂºncia PT nêÂ£o convencer, liste vozes PT (`voices --lang pt`) e passe `--voice <id>` de uma voz PT-BR nativa.

## Notas de operaêÂ§êÂ£o

- O render êÂ© assêÂ­ncrono: o CLI faz polling a cada 8s, atêÂ© ~10 min. No timeout ele imprime o `video_id` ê¢â¬â o vêÂ­deo pode ter ficado pronto depois, e ainda estêÂ¡ no dashboard do HeyGen.
- Um render `failed` aborta com o erro do HeyGen. Falha nêÂ£o devolve crêÂ©dito automaticamente; o delta de quota mostra o que foi cobrado.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>