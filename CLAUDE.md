# Casa em Ordem — sessão 07

Kit digital de organização doméstica (17 PDFs) da Tâmara Cavalcante (Personal Organizer).
Site 100% estático (HTML/CSS/JS puro). Detalhes do produto e do funil: ver `README.md`.

## Onde paramos

_Atualizado em 2026-11-30. Este arquivo foi criado nesta data a partir do histórico do git
(não havia CLAUDE.md antes); itens marcados "a confirmar" não estão registrados em lugar nenhum do repo._

**30/11/2026:** criado este CLAUDE.md; README corrigido (nome do repo e links `file:///` de outro
computador trocados por links relativos); removido `temp_conv.html` (cópia idêntica de
`pdfs/envolva-a-familia.html`).

**Antes disso (19–21/11/2026):**
- Quiz sincronizado: R$ 49,90, Meta Pixel, timer evergreen, UTMs, carrossel; ZIP na jornada.
- LP: carrossel com páginas reais, garantia de 7 dias clara, novo e-mail de contato.
- Removido o pixel 26860613193616264 (de outra conta) da LP e do quiz.
- Copy: removidos contador, estatísticas sem fonte e promessas que o kit não cumpre.
- Preço riscado "De R$ 97,00" mantido por decisão do dono (commit 3e1282a).

**Pendente:**
- [ ] Confirmar onde roda o receptor do webhook da Kiwify → API de Conversões da Meta
      (o quiz manda fbc/fbp/user agent em s1/s2/s3 no checkout, mas o servidor não está neste repo). _a confirmar_
- [ ] Conferir se `vidaemmetodo.com.br/casa-em-ordem/temp_conv.html` sumiu do servidor após o deploy
      (o FTP deploy pode não apagar arquivos remotos; se continuar lá, apagar pelo painel da Locaweb).
- [ ] Branch `master` está obsoleto (todo contido em `main`). Pode ser apagado no GitHub.

**Depende do dono:**
- Dizer o que é prioridade agora (campanhas/criativos, ajustes na LP, order bumps etc.).
- Confirmar o item do webhook/CAPI acima.

## Dados-chave

- **Preço:** R$ 49,90 (riscado "De R$ 97,00"). Garantia 7 dias.
- **Checkout Kiwify:** `https://pay.kiwify.com.br/JuDImie` (LP e quiz).
- **Meta Pixel:** `3613700275452878` ("Casa em ordem"). Não usar nenhum outro pixel.
- **URLs:** LP `vidaemmetodo.com.br/casa-em-ordem/`, quiz `vidaemmetodo.com.br/casa-em-ordem-quiz/`,
  área do comprador `.../casa-em-ordem/jornada-exclusiva-ceo2026/` (fora do Google: noindex/robots).

## Estrutura

- `index.html` — landing page. `privacidade.html`, `termos.html` — páginas legais.
- `casa-em-ordem-quiz/` — quiz de diagnóstico (funil principal de anúncios).
- `jornada-exclusiva-ceo2026/` — área do comprador com downloads.
- `pdfs/`, `PDFs atualizados/`, `materiais/` — arquivos do kit.
- `criativos-ads/` — criativos A/B/C para Meta Ads.
- `executor-kiwify/` — app do Executor para consultar a API pública da Kiwify.

## Deploy

Push em `main` → GitHub Actions (`.github/workflows/deploy.yml`) → FTP Locaweb:
`meu-treino-em-dia/` → `public_html/meu-treino-em-dia` (privacidade, termos e ajuda do app; quem edita é a sessão 14);
raiz → `public_html/casa-em-ordem`, `casa-em-ordem-quiz/` → `public_html/casa-em-ordem-quiz`.
Ou seja: **todo push em main vai ao ar**.

## Regras de trabalho

- Ao terminar qualquer trabalho: commit, push e atualizar o "Onde paramos" acima.
- Copy: nada de estatísticas sem fonte, contadores falsos ou promessas que o kit não entrega.
