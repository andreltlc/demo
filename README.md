# Casa Mangue — demo de site para restaurante

Página estática (HTML + CSS + JS puro, sem build) de um restaurante **fictício**, feita como demonstração de portfólio.

## Estrutura

```
index.html     página completa (estilos e script inline)
images/        fotos dos pratos e do salão (nomes por hash do conteúdo)
vercel.json    cache longo para /images e cabeçalhos de segurança
```

## Deploy no Vercel

**Opção A — via GitHub:** importe este repositório em vercel.com/new.
Framework Preset: `Other`. Build Command: vazio. Output Directory: `.` (raiz).

**Opção B — via CLI:**

```bash
npx vercel --prod
```

## Personalizar

- WhatsApp: variável `WA_NUMBER` no script e os links `wa.me/5581999990000` no HTML.
- Cardápio: array `MENU` no script (`price` em reais; `img` opcional).
- Horários: objeto `SCHEDULE` (minutos desde 00:00) e a tabela `#hoursTable`.

> Como as imagens usam nomes por hash e cache `immutable`, troque o **nome** do arquivo ao substituir uma foto.
