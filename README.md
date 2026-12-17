# Forward Systems · landing

Site em https://forwardsystems.forwardsystems-br.workers.dev/ — uma página só, HTML, CSS e JavaScript à mão.
A esfera e a planta são desenhadas em Canvas 2D, com projeção em perspectiva escrita aqui mesmo: nenhuma biblioteca 3D.

## Como publicar

Cada push no `main` publica sozinho: a Cloudflare (Workers Builds) roda `npx wrangler deploy` e serve a pasta `public/`.
Não há etapa de build.

## Onde mexer

- `public/index.html` — a página inteira. Contato no bloco `CONFIG`, no fim do arquivo: WhatsApp, e-mail e agenda
  aparecem quando preenchidos.
- `public/og.png` — a prévia do link (1200×630). Gerada de `ferramentas/og-card.html`:

  ```
  chrome --headless=new --window-size=1200,630 --screenshot=public/og.png ferramentas/og-card.html
  ```

- Endereço do site mudou (domínio próprio)? Troque `og:url`, `og:image` e `canonical` no topo de `public/index.html`.

Todo texto novo passa pelas regras de comunicação da empresa antes de ir ao ar.
