# App Padre Jardel Phellipe

PWA instalável + APK Android (teste), no padrão do Doce Pomar.

## 📲 Instalar (PWA)

**https://tiagomarcelino1.github.io/padre-jardel-app-web/**

- **Android (Chrome):** abrir o link e tocar em “Instalar o aplicativo” (ou menu ⋮ → Instalar app).
- **iPhone (Safari):** abrir o link → Compartilhar ⬆️ → “Adicionar à Tela de Início”.

## 🤖 APK Android direto

Baixar `padre-jardel.apk` na release **apk-debug** deste repositório e instalar no Android (permitir fontes desconhecidas). Assinatura debug/homologação, para teste. O APK é gerado pelo GitHub Actions (`.github/workflows/build.yml`) a cada push na `main`, com o conteúdo do app embutido (WebView nativo, funciona offline; lives abrem no YouTube).

## Telas

- **Início:** vídeo de boas-vindas, versículo do dia e instalação.
- **Ao Vivo:** paróquia @santoantoniobarbalhaoficial só nos horários de missa (grade protótipo: Matriz dom 9h/18h30, ter/qua/sex 17h, sáb 19h; Rosário dom 6h, seg 17h, qui 19h, sáb 16h — confirmar com a secretaria); padre @padrephellipejardelsh sempre disponível.
- **Liturgia:** player com 5 áudios (1ª Leitura, Salmo falado, Salmo cantado, 2ª Leitura, Evangelho).
- **Bíblia:** versículo do dia, busca e plano de leitura.
- **Café com o Padre:** devocional diário e diário de oração salvo no aparelho.

## Estrutura

`index.html` (app) · `manifest.webmanifest` (standalone) · `sw.js` (offline) · `icons/` (PNG 192/512/maskable/apple, gerados da foto pelo Actions) · `video/boas-vindas.mp4` · `audio/01..05` · `foto-padre.jpg`
