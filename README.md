# Próxima!

Lista de chegada, sorteio de times, cronômetro, placar e artilharia da pelada.
App web estático (um único `index.html`), instalável como PWA e funciona offline.
Os dados ficam salvos no próprio aparelho (`localStorage`).

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `proxima`) e envie os arquivos:
   ```sh
   git add .
   git commit -m "Primeira versão"
   git remote add origin https://github.com/<usuario>/proxima.git
   git push -u origin main
   ```
2. No repositório: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** / pasta **/(root)** → Save
3. Em ~1 minuto o app estará em `https://<usuario>.github.io/proxima/`.

## Atualizações

Ao publicar uma nova versão, aumente `CACHE` em `sw.js` (ex.: `proxima-v2`)
para que os aparelhos com o app instalado baixem os arquivos novos.

## Rodar localmente

```sh
npx serve .
```
(o service worker só funciona via `http://localhost` ou HTTPS, não abrindo o arquivo direto)
