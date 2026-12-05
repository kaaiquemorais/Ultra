# Ultra — tela inicial Avyxyva (fundo preto)

## O que é
- Uma página só (`site/index.html`), sem build e sem dependências.
- Mesmo padrão da página "em construção" da Avyxyva (`../AVYXYVANEWWW/site`): logo AVYXYVA prata
  (símbolo abre desfocado, nome se escreve, reflexo passando em loop).
- Diferenças: **fundo preto** (sem as faixas de luz roxa / sem WebGL), um halo cinza bem suave
  respirando atrás do logo, e o texto **"DESIGN YOUR DREAMS"** com brilho difuso
  (camada de texto desfocada embaixo + faixa de luz larga passando nas duas camadas).
- `site/marca/` (símbolo e nome usados como máscara), `fonts/poppins-600.woff2` e `favicon.png`
  copiados da AVYXYVANEWWW.
- Respeita "reduzir movimento" (só esmaece).
- CSP restritiva no `<meta>` (só recursos do próprio site).

## Testar localmente
- Abrir `site/index.html` com duplo clique.

## Publicação
- GitHub: https://github.com/kaaiquemorais/Ultra (branch main).
- Netlify: projeto `ultra-avyxyva` (publica só a pasta `site/`, ver `netlify.toml`).
  Publicar: `netlify deploy --prod --dir site --site ultra-avyxyva`.
  **Só quando o Kaique pedir.**
