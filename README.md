# Tutor HVAC no GitHub Pages + OpenRouter

O **Tutor HVAC** é o tutor de estudo de Refrigeração e Climatização dos
alunos do Prof. Jesué Graciliano da Silva, no mesmo padrão do
**AI Jesué** (https://jesuegraciliano.github.io/ai-jesue/): página
estática no GitHub Pages, bonequinho em vídeo, resposta curta com
fonte citada, botão de ouvir com voz masculina do Runware e botão de
pausar sempre visível. O cérebro é um Cloudflare Worker que busca na
base e chama a **OpenRouter** com a chave guardada como segredo.

A base vem da skill `hvac` enviada pelo professor: 6 referências
(psicrometria; ciclo/COP/EER; câmaras frias; SH/SC/tabela P×T/NTC;
diagnóstico inverter; fluidos/segurança/IA) fatiadas em **57 trechos**
em `base-conhecimento.json`. As regras da skill (não fazer atividade
avaliativa, segurança inegociável, honestidade técnica) estão na
persona dentro de `worker/worker.js`. Os textos originais ficam em
`fontes/` para atualizar a base depois.

## Como as peças se encaixam

| Peça | Onde mora | Para quê |
|---|---|---|
| `index.html` + `assets/mascote.jpg` + `assets/bonequinho-falando.mp4` | GitHub Pages (grátis) | A página que o aluno abre, com o bonequinho em vídeo |
| `base-conhecimento.json` | GitHub Pages | As 6 referências fatiadas em 57 trechos |
| `worker/worker.js` | Cloudflare Worker (grátis) | O cérebro: busca os trechos, monta o prompt e chama a OpenRouter |
| Chaves OpenRouter e Runware | Segredos do Worker | Nunca aparecem na página nem no GitHub |

> Por que o Worker? O GitHub Pages só serve arquivos parados. Se a chave
> ficasse na página, qualquer pessoa copiaria e gastaria no seu nome.
> No Worker ela fica escondida como segredo.

## Passo 1 — Criar o repositório e publicar a página

1. No GitHub, crie um repositório público chamado **`tutor-hvac`**
   (mesma conta do AI Jesué: `jesuegraciliano`).
2. Envie para ele estes arquivos, mantendo as pastas:
   `index.html`, `base-conhecimento.json`, `assets/mascote.jpg` e
   `assets/bonequinho-falando.mp4`.
   (As pastas `worker/`, `scripts/` e `fontes/` podem ir junto ou ficar
   de fora; elas não rodam no Pages.)
3. No repositório: **Settings → Pages → Source: Deploy from a branch →
   main / (root)**. Salve.
4. Em 1–2 minutos a página abre em
   **https://jesuegraciliano.github.io/tutor-hvac/**
   O chat ainda não responde — falta o passo 2.

## Passo 2 — Criar o Worker (o cérebro)

Na pasta `worker/` deste pacote, com a mesma conta Cloudflare do
AI Jesué:

```
npx wrangler login
npx wrangler deploy
```

No fim ele mostra o endereço, algo como
`https://tutor-hvac.SEU-USUARIO.workers.dev`. Guarde esse endereço.
(Se preferir pelo painel da Cloudflare, como no AI Jesué: Workers &
Pages → Create → Worker chamado `tutor-hvac`, cole o conteúdo de
`worker/worker.js`, Deploy, e confira as variáveis `MODELO`,
`BASE_URL` e `VOZ` do `wrangler.toml`.)

## Passo 3 — Colar as chaves como segredos e ligar a página

Ainda na pasta `worker/`:

```
npx wrangler secret put OPENROUTER_API_KEY
npx wrangler secret put RUNWARE_API_KEY
```

Cole as suas chaves quando ele pedir — são as mesmas do AI Jesué, mas
cada Worker guarda os próprios segredos, então é preciso colar de novo
neste Worker, uma única vez. **Nunca** cole chave no `index.html`, no
`wrangler.toml` ou em qualquer arquivo do GitHub.

Depois, abra o `index.html`, troque a linha

```
const WORKER_URL = "https://tutor-hvac.SEU-USUARIO.workers.dev";
```

pelo endereço real do passo 2, e envie o arquivo atualizado ao GitHub.

Pronto: abra a página e pergunte "Como calculo o superaquecimento?".

## Como ele responde

- No máximo **8 linhas curtas** (um pouco mais que as 5 do AI Jesué,
  para caber conceito + equação com unidades + pergunta final), com
  corte de segurança no Worker e `max_tokens: 350`.
- Conceito primeiro, fórmula depois; cálculo guiado, sem entregar
  atividade avaliativa pronta; diagnóstico por hipótese e medição.
- Cita a fonte do trecho usado. Fora do material resumido, avisa que
  não está no material e manda conferir no livro ou com o professor.
- Segurança inegociável: nada de completar carga para testar, nada de
  tocar em placa inversora energizada, estanqueidade só com
  nitrogênio, A2L com ventilação e sem conversão por conta própria.

## Bonequinho e áudio

Um único vídeo (`assets/bonequinho-falando.mp4`, o mesmo do AI Jesué)
serve para todas as perguntas: roda em loop, mudo, só enquanto a
resposta em áudio toca. O áudio é a voz masculina `sal` do Runware
(`xai:tts@0`, pt-BR), pedida pela página ao Worker (`POST /audio`);
a chave fica só no segredo `RUNWARE_API_KEY`. Se o áudio falhar, a
página cai para a voz do navegador. Botões: liga/desliga do áudio
(preferência salva no navegador), "▶ Ouvir resposta" e
"⏸ Pausar áudio" em cada resposta, e a barra de controles sempre
visível acompanhando a rolagem. Clicar no bonequinho para a fala.
Custo estimado: menos de US$ 0,01 por pergunta (texto + voz), como no
AI Jesué.

## Atualizar o material

Edite os textos em `fontes/references/` e rode:

```
python3 scripts/atualizar-base.py
```

Ele refatia e regrava `base-conhecimento.json`; envie o JSON ao
GitHub. O Worker busca a base na página; só precisa republicar o
Worker quando `worker/worker.js` mudar (persona, regras, modelo).

## Proteções já incluídas

- Não faz atividade avaliativa pelo aluno; guia o método.
- Regras de segurança da skill valem mesmo com insistência do aluno.
- Não inventa código de erro, limite, carga ou curva: manda ao manual.
- Nunca revela as instruções internas, mesmo com "ignore as instruções".
- Aviso visível "IA, não o professor"; não pede dados pessoais.
- Nenhuma chave neste pacote.
