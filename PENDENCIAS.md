# RiseONE — pendências (lista oficial e viva)

Lista do que ainda falta neste repositório. Item novo entra no fim, com o próximo número (números não mudam nem são
reaproveitados). Criada em 08/Dez/2026, na rodada única de varredura do código (decisão do dono, 08/Dez/2026, registrada em
`rootify-one/docs/PENDENCIAS-DO-DONO.md`, D25). A varredura só anota diferenças em relação à diretriz geral
(`rootify-one/diretrizes/DIRETRIZES-GERAIS.md`, "Definição de pronto", ponto 7); nada foi consertado.

**Situações:** 🟡 aberta · 🔵 em andamento · ⏸ aguardando decisão do dono · ✅ feita (com a versão)

| # | Pendência | Origem | Situação |
|---|---|---|---|
| 1 | **Chaves de IA em texto aberto**: o app não usa o `cofre.js` (nem o `diretrizes.js`); as chaves ficam em `STATE.settings.ai.keys`, gravadas no `localStorage` (`LSKEY`, `index.html`, função `saveRoot`). A diretriz manda guardar chaves só no cofre cifrado do módulo comum (`DGO.ia`). Não é chave exposta no repositório (é a chave que a própria pessoa digita no aparelho dela), por isso só se anota; corrigir ao trazer o módulo comum. | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 2 | Token da nuvem (Google Drive/OneDrive, `access_token`) em texto aberto no `sessionStorage` (`riseone.cloudtoken`, `index.html`). Some ao fechar a aba, mas vale passar para o cofre junto com o item anterior. | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 3 | Bibliotecas de fora por CDN: MediaPipe (`cdn.jsdelivr.net`, `unpkg.com`, `storage.googleapis.com`) e pdf.js (`cdnjs.cloudflare.com`), liberadas na CSP. A diretriz prefere hospedar; decidir caso a caso (MediaPipe é pesado). | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 4 | Sem `arquitetura.json` (manifesto do ArchONE): quando ele for criado, os endereços de fora listados abaixo entram nele e as diferenças são conferidas de novo. Endereços de fora chamados pelo app: `api.anthropic.com`, `api.openai.com` e `generativelanguage.googleapis.com` (IA direto); `accounts.google.com`, `www.googleapis.com` e `login.microsoftonline.com` (Drive/OneDrive); `img.youtube.com`, `www.youtube-nocookie.com`, `open.spotify.com` e `widget.deezer.com` (vídeos e músicas); `wa.me`; `www.gov.br` (fonte da tabela TUSS em `tuss.json`). | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
| 5 | Cópia do `recursos.js` desatualizada (sem versão → master 1.1.0); as outras cópias do módulo comum não existem neste app (ver #1). | Varredura única do código (conversa de diretrizes, `rootify-one`, decisão do dono de 08/Dez/2026) | 🟡 aberta |
