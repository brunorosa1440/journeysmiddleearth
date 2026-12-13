# Paths of Middle-earth

Jogo cooperativo de fã, para uso pessoal, inspirado em *Journeys in Middle-earth* e *Legends of Andor*. Tudo corre num só ficheiro: `index.html`.

## Jogar

Ativa o GitHub Pages neste repositório:

1. **Settings → Pages**
2. Em **Build and deployment**, escolhe **Deploy from a branch**
3. Branch **main**, pasta **/ (root)** → **Save**

Ao fim de um minuto o jogo fica em `https://brunorosa1440.github.io/journeysmiddleearth/`.

O tabuleiro 3D carrega a biblioteca three.js da internet. Sem ligação, o jogo passa para o mapa 2D.

## Imagens partilhadas entre computadores

As imagens que carregas em **Settings** (heróis, cenários, inimigos, fundo do menu) podem ficar gravadas neste repositório, em `assets/images/`, com a lista em `assets/images.json`. Qualquer computador que abra o jogo pelo GitHub Pages passa a vê-las.

Para isso, no computador onde carregas as imagens:

1. Cria um **fine-grained token** em GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens:
   - **Repository access:** só este repositório
   - **Permissions → Contents:** Read and write
2. No jogo, abre **Settings → GitHub**, confirma o owner e o repositório, cola o token e carrega em **Save** e depois em **Test connection**.
3. A partir daí, cada imagem que carregares (Change) é enviada para o repositório. O botão **Upload local images** envia as que já tinhas carregado antes.

O token fica guardado apenas no browser desse computador. Os computadores que só jogam não precisam dele.

Nota: o GitHub Pages é público, e as imagens que enviares ficam visíveis para quem tiver o link.
