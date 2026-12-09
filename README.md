# Luzart Tattoo — site do estúdio

Site estático (HTML + CSS + JS num único `index.html`, mais a pasta `assets/`). Não precisa de build.

**Endereço do estúdio:** R. dos Ilhéus, 38 - Centro, Florianópolis - SC, 88010-560

## Publicar na Vercel

1. Na Vercel: **Add New → Project → Import** este repositório.
2. Framework: **Other**. Build command: vazio. Output directory: `.` (raiz).
3. **Deploy.** Depois, em **Settings → Domains**, conecte o domínio (ex.: `luzarttattoo.com.br`).

O `vercel.json` já configura o cache das imagens e do vídeo. O `_headers` faz o mesmo na Netlify.

## Seções

1. **Topo:** vídeo em loop (5 s, sem som), menu e idiomas PT / EN / ES.
2. **Estilos do estúdio:** carrossel com foto e texto otimizado para busca.
3. **Nossos artistas:** um bloco por artista, com foto, Instagram, botão de WhatsApp e carrossel de trabalhos.
4. **Avaliações do Google:** nota 5,0 (252), avaliações reais e botão "Avaliar no Google".
5. **O estúdio:** texto, carrossel de fotos e mapa interativo do Google.
6. **Orçamento:** formulário que abre o WhatsApp do Rafael Luz com tudo preenchido.

## Onde editar

Tudo fica no fim do `index.html`, no objeto `site`:

| Campo | O que é |
|---|---|
| `whatsappBase` | WhatsApp que recebe os orçamentos do formulário |
| `artistas` | Nome, especialidade, Instagram, WhatsApp, foto e `trabalhos` (fotos do carrossel) |
| `estilos` | Cards do carrossel de estilos |
| `avaliacoes` | Avaliações do Google |
| `estudioFotos` | Fotos do espaço |
| `mapa`, `mapaLink`, `google`, `googleAvaliar` | Links do Google Maps e das avaliações |

Os textos fixos ficam em `I18N` (pt, en, es).

## Modo de teste

Abra o site com `?teste` no fim do endereço (`seusite.com/?teste`). O formulário mostra o que seria enviado, sem abrir o WhatsApp.

## Atualizar uma foto

As fotos ficam guardadas em cache por 1 ano. Para trocar uma foto, use um arquivo com **nome novo** (ex.: `rafael-08.webp`) e atualize o nome no `index.html`.
