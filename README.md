# Sky Obby 3D — pacote para GitHub Pages

## Conteúdo
- `index.html`: cópia do arquivo enviado, renomeada para o nome exigido pelo GitHub Pages.
- `manifest.json`: metadados PWA e ícones.
- `sw.js`: cache básico do aplicativo.
- `icons/`: ícones 192×192 e 512×512.

## Publicar
1. Crie um repositório no GitHub.
2. Envie **todos os arquivos e a pasta `icons`**, mantendo esta estrutura.
3. Abra **Settings → Pages**.
4. Em Build and deployment, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
5. Salve e aguarde a publicação. Abra a URL `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Importante sobre esta cópia
O `index.html` foi preservado sem alterações no código do jogo, conforme solicitado. Porém, o arquivo recebido já contém trechos literais `<!-- ... existing code ... -->` no lugar de partes do HTML/CSS/JavaScript. Isso não foi reconstruído para não modificar o jogo. Portanto, este pacote organiza os arquivos para o GitHub Pages, mas não pode garantir que o jogo funcione até que o HTML original esteja completo.

O HTML também contém uma configuração PWA dinâmica própria. Os arquivos `manifest.json` e `sw.js` deste pacote ficam disponíveis como arquivos estáticos, mas o código existente pode substituir o manifesto dinâmico e tentar registrar seu próprio Service Worker. Nenhuma lógica de jogo foi alterada.

## Observação
GitHub Pages hospeda o site/PWA. Para gerar um APK Android, será necessário empacotar a URL publicada com uma ferramenta apropriada; isso não é feito automaticamente pelo GitHub Pages.
