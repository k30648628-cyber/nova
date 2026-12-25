# NOVA — versão web para iPhone e celulares

Esta versão está sendo preparada em uma branch separada chamada `ios-web`. Ela não altera a versão Android publicada na branch `main`.

## Como funciona
- Usa a interface web compactada já presente em `www/index.html.gz.b64`.
- A página de entrada abre essa interface no navegador.
- Inclui manifesto e service worker para permitir instalação como app web (PWA).

## Publicação de teste
No GitHub, abra **Settings → Pages** deste repositório e configure:
- **Source:** Deploy from a branch
- **Branch:** `ios-web`
- **Folder:** `/ (root)`

Depois que o GitHub Pages publicar, abra o endereço no Safari do iPhone, toque em **Compartilhar** e escolha **Adicionar à Tela de Início**.

## Observações
Esta é uma versão web instalável, não um arquivo IPA nem um app distribuído pelo TestFlight. O comportamento real precisa ser testado no Safari/iPhone. O projeto Android da branch `main` permanece separado e inalterado.