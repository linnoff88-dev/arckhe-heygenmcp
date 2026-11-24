# heygenmcp

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Skills de **vÃ­deo de avatar falante no HeyGen** para o Claude Code. Roteiro de texto â†’ MP4, entregue no Telegram. Um comando, sem dependÃªncias (Node 18+ nativo).

Duas skills geram o vÃ­deo â€” a diferenÃ§a entre elas Ã© **qual cofre paga**:

| Skill | O que faz | Cofre que gasta |
|---|---|---|
| `heygen-cli` | O motor: roteiro â†’ MP4 via API v2/v3. Lista vozes, avatares e looks; mede o custo real. | pool de **API** (Pay-As-You-Go) |
| `heygen-mcp` | Mesma geraÃ§Ã£o, via MCP remoto (OAuth). | crÃ©ditos da **assinatura** |

O HeyGen tem dois cofres separados que nÃ£o se cruzam: gastar API nÃ£o consome a assinatura, e vice-versa. Escolha a skill pelo cofre que vocÃª quer queimar.

Este repo Ã© **sÃ³ o operacional**: nenhum dado de conta, nenhum ID, nenhum look. A camada pessoal â€” qual avatar Ã© seu, quais looks existem, qual voz Ã© a sua â€” mora **fora daqui**, em config local e, se vocÃª quiser, numa skill prÃ³pria num repo privado seu (veja [Camada pessoal](#camada-pessoal-fica-fora-deste-repo)).

## Instalar

Requer **Node 18+** (fetch/FormData/Blob nativos â€” zero `npm install`).

As skills precisam estar visÃ­veis em `~/.claude/skills/`. Symlink, assim editar aqui jÃ¡ vale na hora:

```bash
git clone git@github.com:linnoff88-dev/heygenmcp.git ~/projetos/heygenmcp
cd ~/projetos/heygenmcp
for s in heygen-cli heygen-mcp; do
  ln -s "$PWD/skills/$s" ~/.claude/skills/$s
done
```

Depois configure a API key e os IDs (prÃ³xima seÃ§Ã£o). Teste sem gastar nada:

```bash
node skills/heygen-cli/scripts/heygen.mjs --text "teste" --dry-run
```

## ConfiguraÃ§Ã£o â€” fora deste repo, de propÃ³sito

Nada de segredo mora aqui. O cÃ³digo sÃ³ conhece **slugs** (`escritorio`, `estudio`); os identificadores reais vivem em dois arquivos locais que nenhum repo alcanÃ§a:

**1. `~/.config/heygen/.env`** â€” copie do [`.env.example`](.env.example) e preencha:

```bash
cp .env.example ~/.config/heygen/.env && chmod 600 ~/.config/heygen/.env
```

SÃ³ `HEYGEN_API_KEY` Ã© obrigatÃ³ria. `HEYGEN_AVATAR_ID`/`HEYGEN_VOICE_ID` sÃ£o o default de quem nÃ£o usa looks; `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` ligam a entrega no bot â€” sem eles o vÃ­deo sÃ³ Ã© salvo local.

**2. `~/.config/heygen/looks.json`** (permissÃ£o `600`) â€” opcional, e o coraÃ§Ã£o da parte pessoal: o mapa `slug â†’ avatar`.

```json
{
  "default": "escritorio",
  "looks": {
    "escritorio": {
      "id": "<avatar_id>",
      "voice": "<voice_id opcional â€” fixa a voz deste look>",
      "desc": "de camisa, mesa de escritÃ³rio",
      "type": "digital_twin",
      "orient": "landscape"
    }
  },
  "env_path": "/caminho/opcional/para/outro/.env",
  "out_dir": "/caminho/opcional/de/saida",
  "env_names": { "voice": "MEU_NOME_DE_VAR" }
}
```

| Chave | Para quÃª |
|---|---|
| `looks` | mapa `slug â†’ { id, voice?, desc?, type?, orient? }` |
| `default` | slug usado quando vocÃª nÃ£o passa `--look`/`--avatar` |
| `env_path` | usar um `.env` que jÃ¡ existe em outro lugar, em vez de `~/.config/heygen/.env` |
| `out_dir` | base de saÃ­da (default: `~/heygen-output`) |
| `env_names` | **nomes** (nÃ£o valores) das variÃ¡veis, se seu `.env` jÃ¡ usa outra convenÃ§Ã£o |

`env_names` existe para encaixar num setup que jÃ¡ existe sem renomear nada: se seu `.env` chama a voz de `HEYGEN_VOICE_ID_FULANO`, mapeie aqui. As chaves aceitas sÃ£o `api_key`, `avatar`, `voice`, `tg_token`, `tg_chat`.

O campo `voice` do look existe por um motivo concreto: um avatar que **nÃ£o** Ã© o seu clone nÃ£o pode herdar a voz clonada dele. PrecedÃªncia da voz: **`--voice` explÃ­cito > voz do look > `.env`**.

Um slug inexistente **aborta** com a lista de slugs vÃ¡lidos â€” nunca cai no default calado. Isso Ã© deliberado: um look errado sÃ³ se descobriria depois de pagar o render.

Todos os caminhos aceitam override por env var: `HEYGEN_LOOKS_PATH`, `HEYGEN_ENV_PATH`, `HEYGEN_OUT_DIR`.

## Camada pessoal: fica fora deste repo

**Por que essa separaÃ§Ã£o Ã© regra dura:** repo privado vira pÃºblico, e o histÃ³rico do git nÃ£o esquece. Um ID commitado uma vez fica lÃ¡ para sempre, mesmo apagado no commit seguinte. Por isso, nunca entram aqui: `avatar_id`, `voice_id`, API key, token de bot â€” nem em SKILL.md, nem em README, guia, commit ou issue.

O mesmo vale para o que **nÃ£o Ã© credencial mas Ã© seu**: os nomes e descriÃ§Ãµes dos seus looks, o caminho do seu `.env`, o seu pipeline de entrega. Isso nÃ£o Ã© cÃ³digo compartilhÃ¡vel â€” Ã© dado pessoal. O lugar dele Ã© o `looks.json` local e, se vocÃª quiser uma skill que escolha o look por nome ("o de camisa branca", "o do estÃºdio"), um **repo privado seu**, que constrÃ³i por cima destas skills. O `.gitignore` daqui recusa `skills/avatar-*/` como rede de seguranÃ§a.

## Buscar: vozes, avatares e looks

Antes de gerar, descubra o que existe na conta. Os trÃªs subcomandos sÃ£o de leitura e **nÃ£o gastam crÃ©ditos**:

```bash
node skills/heygen-cli/scripts/heygen.mjs looks              # slugs locais (nÃ£o chama a API)
node skills/heygen-cli/scripts/heygen.mjs voices             # todas as vozes da conta
node skills/heygen-cli/scripts/heygen.mjs voices --lang pt   # sÃ³ portuguÃªs
node skills/heygen-cli/scripts/heygen.mjs avatars            # seus grupos de avatar
```

- **`looks`** lÃª sÃ³ o `looks.json` local: slug, descriÃ§Ã£o, tipo, orientaÃ§Ã£o, e marca o default.
- **`voices`** imprime `voice_id Â· nome Â· [idioma/gÃªnero]`, atÃ© 60 por vez (avisa quantas sobraram). O `--lang` aceita atalho: `pt`, `pt-br`, `portugues`, `en`, `es` â€” o CLI traduz para o formato do HeyGen, que filtra pelo **nome do idioma por extenso** (`Portuguese`), nÃ£o pelo cÃ³digo ISO. Por isso `--lang pt` funciona, mas um `pt` cru contra a API nÃ£o funcionaria.
- **`avatars`** lista os grupos de avatar da conta (id, nome, tipo).

Para descobrir quais engines um avatar aceita, use `--dry-run`: ele consulta `GET /v3/avatars/looks/<id>` e imprime `supported_api_engines`.

## Gerar

```bash
# o bÃ¡sico â€” a fala Ã© o Ãºnico campo obrigatÃ³rio
node skills/heygen-cli/scripts/heygen.mjs --text "O trem da IA jÃ¡ saiu da estaÃ§Ã£o."

# roteiro em arquivo, 16:9, sem mandar no bot
node skills/heygen-cli/scripts/heygen.mjs \
  --text-file roteiro.txt --look <slug> --ratio 16:9 --slug minha-campanha --no-send
```

### OpÃ§Ãµes

| Flag | Default | Para quÃª |
|---|---|---|
| `--text` / `--text-file` | â€” (obrigatÃ³rio) | a fala do avatar |
| `--look <slug>` | â€” | look por nome; resolve o avatar (e a voz, se o look fixar) |
| `--avatar <id>` | look default, ou `HEYGEN_AVATAR_ID` | avatar cru, sem passar pelo `looks.json` |
| `--voice <id>` | voz do look, ou `HEYGEN_VOICE_ID` | trocar a voz |
| `--ratio` | `9:16` | `9:16` Reels Â· `16:9` YouTube Â· `1:1` Â· `4:5` |
| `--res` | `720p` | `720p` Â· `1080p` Â· `4k` |
| `--locale` | `pt-BR` | idioma da voz â€” **mantÃ©m portuguÃªs** |
| `--engine` | `avatar_iii` | `avatar_iii` Â· `avatar_iv` Â· `avatar_v` |
| `--slug` | derivado da fala | nome da pasta de saÃ­da |
| `--title` | o `<slug>` | tÃ­tulo no dashboard do HeyGen |
| `--out-dir` | `~/heygen-output` (ou `out_dir` do config) | base da saÃ­da |
| `--no-send` | (envia) | nÃ£o mandar no bot, sÃ³ salvar local |
| `--dry-run` | â€” | valida key/avatar/voz/engine **sem gerar** (custo 0) |

## Engines: III, IV e V

Na API v3 a engine Ã© **campo do request** (`engine: { type: "avatar_iii" }`), **nÃ£o** propriedade do avatar: o mesmo `avatar_id` pode rodar nas trÃªs, desde que a conta as suporte.

| Engine | Quando |
|---|---|
| `avatar_iii` | **default deste CLI.** Escolha explÃ­cita, nÃ£o heranÃ§a. |
| `avatar_iv` | **o que o HeyGen assume se vocÃª omitir o campo.** |
| `avatar_v` | a mais recente. |

**Omitir a engine jÃ¡ Ã© uma escolha â€” e a errada.** O silÃªncio vira `avatar_iv` sem aviso, com custo e resultado diferentes do que vocÃª imaginou. Por isso o CLI **sempre** manda a engine explÃ­cita.

O CLI valida a engine contra `supported_api_engines` do avatar **antes** de gerar e aborta se nÃ£o for aceita â€” falhar de graÃ§a Ã© melhor que pagar por um render errado.

Uma ressalva de billing: pela skill `heygen-mcp`, se a tool do MCP nÃ£o expuser um parÃ¢metro de engine, **nÃ£o presuma que o `avatar_iii` foi aplicado** â€” o vÃ­deo sai em Avatar IV. Nesse caso vale usar o `heygen-cli`, que tem `--engine`.

## Custos: meÃ§a, nÃ£o estime

**NÃ£o hÃ¡ tabela de preÃ§os neste README de propÃ³sito** â€” preÃ§o de render varia com engine, resoluÃ§Ã£o, duraÃ§Ã£o e plano, e um nÃºmero desatualizado aqui Ã© pior que nÃºmero nenhum. O CLI **mede o custo real** em vez de estimar:

1. lÃª a quota de API **antes** do render (`GET /v2/user/remaining_quota`);
2. lÃª de novo **depois**;
3. o **delta** Ã© o custo real, impresso no terminal, na legenda do Telegram e gravado em `resultado.json` (`cost_api_credits`).

Como gastar menos:

- **`--dry-run` antes de todo render novo.** Custo 0. Confere key, avatar, voz e engine â€” os quatro erros que sÃ³ apareceriam depois de pagar.
- **`720p` Ã© o default** porque Ã© o mais barato; suba para `1080p`/`4k` sÃ³ quando o destino exigir.
- `digital_twin` e `photo_avatar` custam diferente. **Leia o custo que o CLI imprime**, nÃ£o estime pelo tipo.
- A quota de API e os crÃ©ditos da assinatura sÃ£o cofres distintos: se um acabar, a skill irmÃ£ ainda gera.

## Formatos e entrega

O `--ratio` acompanha o destino: `9:16` para Reels/Shorts (default), `16:9` para YouTube, `1:1` e `4:5` para feed.

AtenÃ§Ã£o ao enquadramento: um avatar **landscape** funciona em `9:16`, mas foi pensado para `16:9` â€” o corte em Reels pode ficar ruim. O subcomando `looks` mostra a orientaÃ§Ã£o de cada um; se o corte nÃ£o fechar, gere em `16:9`.

Terminado o render, o CLI baixa o MP4 e â€” se o Telegram estiver configurado â€” envia ao bot (`sendVideo`) com uma legenda que declara **como foi feito e quanto custou**: ratio, resoluÃ§Ã£o, locale, engine, tamanho do arquivo e o custo medido. Suprima com `--no-send`.

Cada render deixa uma pasta em `<out_dir>/<slug>/`:

| Arquivo | ConteÃºdo |
|---|---|
| `<slug>.mp4` | o vÃ­deo |
| `roteiro.txt` | a fala exata usada |
| `resultado.json` | `video_id`, caminho, tamanho, **custo medido**, quota restante, ratio, res, locale |

O envio sÃ³ acontece se `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID` existirem no `.env`; sem eles, o vÃ­deo fica salvo local e o CLI diz que o envio foi pulado.

## Legenda: sÃ³ existe se vocÃª pedir no estÃºdio

O `video_status.get` devolve trÃªs campos de legenda: `video_url` (MP4 **sem**
legenda queimada), `video_url_caption` (o mesmo vÃ­deo **com** a legenda
queimada) e `caption_url` (a legenda solta). O CLI baixa **sempre o
`video_url`**, o limpo.

**NÃ£o hÃ¡ o que escolher no download.** Ã‰ um `GET` numa URL pronta â€” sem
`?estilo=`, `?formato=`, `?idioma=`; e os endpoints de legenda da API
(`v1/video.caption`, `v2/video/caption`, `v1/video.subtitle`, `v1/caption.list`,
`v2/caption_styles`, `v2/video/<id>`) dÃ£o **404**. Estilo, fonte e posiÃ§Ã£o se
decidem **no estÃºdio, antes de renderizar** â€” depois estÃ£o nos pixels, e sÃ³
regravando.

Medido em 2026-08-01, nos 25 vÃ­deos completos mais recentes da conta:
`video_url_caption` nulo e `caption_url` vazio em todos. **NÃ£o testado:** o que
acontece com a legenda ligada no estÃºdio.

## PortuguÃªs Ã© o ponto de risco

Clones de voz costumam ficar cadastrados como *English* na conta, mesmo quando a pessoa fala portuguÃªs. Por isso o CLI forÃ§a `voice_settings.locale = pt-BR` â€” **sem isso a pronÃºncia sai em inglÃªs**. Confira o primeiro render de ouvido; se a pronÃºncia PT nÃ£o convencer, liste vozes PT (`voices --lang pt`) e passe `--voice <id>` de uma voz PT-BR nativa.

## Notas de operaÃ§Ã£o

- O render Ã© assÃ­ncrono: o CLI faz polling a cada 8s, atÃ© ~10 min. No timeout ele imprime o `video_id` â€” o vÃ­deo pode ter ficado pronto depois, e ainda estÃ¡ no dashboard do HeyGen.
- Um render `failed` aborta com o erro do HeyGen. Falha nÃ£o devolve crÃ©dito automaticamente; o delta de quota mostra o que foi cobrado.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>