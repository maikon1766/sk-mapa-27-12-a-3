# 🧬 Receita para recriar: 🗺 SK Mapa

_Gerada sem IA, lendo 36 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** 🗺 SK Mapa
- **Partes de código:** 11 (2 tela, 8 logica, 0 servidor, 0 dados, 1 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** nenhuma

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-base.js         ← SK Mapa — 00-base.js · estado, salvar sozinho (IndexedDB), avisos, bai (era js/00-base.js)
js/15-importar.js     ← SK Mapa — 10-importar.js · 📦 zip · 📁 pasta · 🐙 repositório do GitHu (era js/10-importar.js)
js/20-mapa.js         ← SK Mapa — 20-mapa.js · lê o projeto: funções (com a linha), quem impor (era js/20-mapa.js)
js/25-ia.js           ← SK Mapa — 30-ia.js · IA econômica, qualquer modelo. Para a IA vai SÓ:  (era js/30-ia.js)
js/30-notas.js        ← SK Mapa — 40-notas.js · 📒 notas (cada resposta da IA fica guardada) e (era js/40-notas.js)
js/35-previa.js       ← SK Mapa — 50-previa.js · 👁 prévia que roda a página com o CSS e o JS  (era js/50-previa.js)
js/40-terminal.js     ← SK Mapa — 60-terminal.js · ⌨ mini terminal (o mesmo jeito do Um por Um (era js/60-terminal.js)
js/45-hub.js          ← SK-Mapa-27-12-A (3) — SK-Mapa-27-12-A (3) (era hub.html)
js/50-inicio.js       ← 🗺 SK Mapa (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `js/00-base.js` | `js/10-base.js` | logica | SK Mapa — 00-base.js · estado, salvar sozinho (IndexedDB), avisos, baixar/compartilhar | — |
| 2 | `js/10-importar.js` | `js/15-importar.js` | logica | SK Mapa — 10-importar.js · 📦 zip · 📁 pasta · 🐙 repositório do GitHub (token fica só no  | — |
| 3 | `js/20-mapa.js` | `js/20-mapa.js` | logica | SK Mapa — 20-mapa.js · lê o projeto: funções (com a linha), quem importa quem, rotas, e o  | — |
| 4 | `js/30-ia.js` | `js/25-ia.js` | logica | SK Mapa — 30-ia.js · IA econômica, qualquer modelo. Para a IA vai SÓ: o seu prompt (campin | — |
| 5 | `js/40-notas.js` | `js/30-notas.js` | logica | SK Mapa — 40-notas.js · 📒 notas (cada resposta da IA fica guardada) e ✏️ rascunhos (códig | — |
| 6 | `js/50-previa.js` | `js/35-previa.js` | logica | SK Mapa — 50-previa.js · 👁 prévia que roda a página com o CSS e o JS do projeto dentro, e | — |
| 7 | `js/60-terminal.js` | `js/40-terminal.js` | logica | SK Mapa — 60-terminal.js · ⌨ mini terminal (o mesmo jeito do Um por Um): conversa com o tt | — |
| 8 | `js/99-app.js` | css/app.css | logica | SK Mapa — 99-app.js · as abas e os botões | — |
| 9 | `hub.html` | `js/45-hub.js` | tela | SK-Mapa-27-12-A (3) — SK-Mapa-27-12-A (3) | hub.webmanifest, favicon.ico, icon.svg, apple-touch-icon.png |
| 10 | `css/app.css` | css/app.css | estilo | — | — |
| 11 | `index.html` | `js/50-inicio.js` | tela | 🗺 SK Mapa | app.css, manifest.json, favicon.ico, icon.svg |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "🗺 SK Mapa" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-base.js` (era `js/00-base.js`, 49 linhas)

```text
Crie js/10-base.js. Ele faz: SK Mapa — 00-base.js · estado, salvar sozinho (IndexedDB), avisos, baixar/compartilhar.
No app original ele tinha estas funções/partes: abrirDB, put, get, keys, del.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-importar.js` (era `js/10-importar.js`, 35 linhas)

```text
Crie js/15-importar.js. Ele faz: SK Mapa — 10-importar.js · 📦 zip · 📁 pasta · 🐙 repositório do GitHub (token fica só no aparelho).
No app original ele tinha estas funções/partes: deZip, dePasta, repos, b64, deRepo.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-mapa.js` (era `js/20-mapa.js`, 87 linhas)

```text
Crie js/20-mapa.js. Ele faz: SK Mapa — 20-mapa.js · lê o projeto: funções (com a linha), quem importa quem, rotas, e o que cada parte faz. Desenha o projeto (SVG) e faz o PLANO DE FUNÇÕES — e um plano curtinho em texto para a IA saber onde ir.
No app original ele tinha estas funções/partes: tipoDe, funcoesJS, funcoesPy, normal, resolver, analisar, desenho, dirDe, pasta, planoTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-ia.js` (era `js/30-ia.js`, 94 linhas)

```text
Crie js/25-ia.js. Ele faz: SK Mapa — 30-ia.js · IA econômica, qualquer modelo. Para a IA vai SÓ: o seu prompt (campinho, pode ficar vazio) + o que o botão manda (o plano, ou UM arquivo). Nada escondido, sem histórico nos botões. O chat livre manda só as últimas mensagens.
No app original ele tinha estas funções/partes: chamar, nota, corta, lang, resumirTodos, perguntarPlano, acaoArquivo, chat.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-notas.js` (era `js/40-notas.js`, 30 linhas)

```text
Crie js/30-notas.js. Ele faz: SK Mapa — 40-notas.js · 📒 notas (cada resposta da IA fica guardada) e ✏️ rascunhos (código refatorado): ver a diferença, ✅ aplicar no projeto (guarda o original), ↩ desfazer, ⬇ baixar notas e a versão funcional (.zip).
No app original ele tinha estas funções/partes: diff, aplicar, desfazer, jogarFora, notasMD, zipProjeto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-previa.js` (era `js/50-previa.js`, 22 linhas)

```text
Crie js/35-previa.js. Ele faz: SK Mapa — 50-previa.js · 👁 prévia que roda a página com o CSS e o JS do projeto dentro, e 🐞 registro de erros.
No app original ele tinha estas funções/partes: normal, externo, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-terminal.js` (era `js/60-terminal.js`, 20 linhas)

```text
Crie js/40-terminal.js. Ele faz: SK Mapa — 60-terminal.js · ⌨ mini terminal (o mesmo jeito do Um por Um): conversa com o ttyd do Termux ou do PC. No Termux:  pkg install ttyd  →  ttyd -W -i 127.0.0.1 -p 7681 bash    (o 📋 copia esse comando).
No app original ele tinha estas funções/partes: ligar, mandar, desligar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-hub.js` (era `hub.html`, 81 linhas)

```text
Crie js/45-hub.js. Ele faz: SK-Mapa-27-12-A (3) — SK-Mapa-27-12-A (3).
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-inicio.js` (era `index.html`, 46 linhas)

```text
Crie js/50-inicio.js. Ele faz: 🗺 SK Mapa.
No app original ele tinha estas funções/partes: desligar, rol.
Ele usa o que já foi criado em: js/10-base.js, js/15-importar.js, js/20-mapa.js, js/25-ia.js, js/30-notas.js, js/35-previa.js, js/40-terminal.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-base.js, js/15-importar.js, js/20-mapa.js, js/25-ia.js, js/30-notas.js, js/35-previa.js, js/40-terminal.js, js/45-hub.js, js/50-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
