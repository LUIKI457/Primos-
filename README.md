# Caos Tropical Updates

Site PWA de downloads com scanner automático. **Os ZIPs atuais ficam na raiz do repositório** e são detectados pelo nome original — não renomeie nem cadastre manualmente.

## Como funciona
- O catálogo consulta a API pública do GitHub e lista todo arquivo cujo nome termina em `.zip` na raiz.
- Cada cartão oferece download e análise da estrutura do ZIP.
- A análise mostra os primeiros 40 caminhos de arquivos dentro do pacote.
- Interface PWA instala no celular e mantém a interface em cache.

## Publicar
Ative GitHub Pages em **Settings → Pages → Deploy from a branch → main → /(root)**.

## Adicionar atualizações
Envie qualquer ZIP para a raiz deste repositório, com o nome que quiser. Depois do commit, abra o site e toque em **Atualizar lista**. Não precisa editar código.

## Limites
A listagem exige internet e repositório público. A análise abre ZIPs de até 100 MB no navegador; arquivos maiores continuam baixáveis. O leitor JSZip é carregado por CDN. O cache offline cobre a interface, não os ZIPs.
