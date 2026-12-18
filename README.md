# Apresentações em PowerPoint — 5.º ano

Site com tutoriais passo a passo para alunos do 5.º ano aprenderem a fazer apresentações no PowerPoint do Office 365.

- **Aulas 1 a 7**: tutoriais (entrar no Office 365, texto, design, imagens, formas, animações, apresentar).
- **Aulas 8 a 10**: projeto final. Cada aluno faz uma apresentação sobre o tema de que mais gosta.

Cada aula tem uma **Missão** (lista de tarefas que fica guardada no browser) e um **Desafio** (perguntas de escolha múltipla). Há ainda uma página **Socorro!** com soluções para os problemas mais comuns.

## Ficheiros

| Ficheiro | Conteúdo |
|---|---|
| `index.html` | Página inicial com o mapa das 10 aulas |
| `aula1.html` … `aula10.html` | Uma página por aula |
| `ajuda.html` | Socorro! (problemas comuns e atalhos de teclado) |
| `css/estilo.css` | Aspeto do site |
| `js/script.js` | Missões, desafios, ficha de planeamento e progresso |

## Ícones dos botões

Os nomes dos botões do PowerPoint aparecem com um pequeno desenho, parecido com o do PowerPoint (não são as imagens oficiais). Os desenhos estão no `css/estilo.css`; a pasta `img/icones/` tem cópias só para esta tabela.

**Botão com caixa** (nome do botão escrito):

| Ícone | Botão | Como escrever no HTML |
|---|---|---|
| <img src="img/icones/em-branco.svg" width="22" alt=""> | Apresentação em branco | `<span class="btn-ppt ic ic-em-branco">…</span>` |
| <img src="img/icones/novo-diap.svg" width="22" alt=""> | Novo Diapositivo | `<span class="btn-ppt ic ic-novo-diap">…</span>` |
| <img src="img/icones/designer.svg" width="22" alt=""> | Designer | `<span class="btn-ppt ic ic-designer">…</span>` |
| <img src="img/icones/imagens.svg" width="22" alt=""> | Imagens | `<span class="btn-ppt ic ic-imagens">…</span>` |
| <img src="img/icones/stock.svg" width="22" alt=""> | Imagens do Banco de Imagens | `<span class="btn-ppt ic ic-stock">…</span>` |
| <img src="img/icones/formas.svg" width="22" alt=""> | Formas | `<span class="btn-ppt ic ic-formas">…</span>` |
| <img src="img/icones/icones.svg" width="22" alt=""> | Ícones | `<span class="btn-ppt ic ic-icones">…</span>` |
| <img src="img/icones/caixa-texto.svg" width="22" alt=""> | Caixa de Texto | `<span class="btn-ppt ic ic-caixa-texto">…</span>` |
| <img src="img/icones/smartart.svg" width="22" alt=""> | SmartArt | `<span class="btn-ppt ic ic-smartart">…</span>` |
| <img src="img/icones/aplicar-todos.svg" width="22" alt=""> | Aplicar a Todos | `<span class="btn-ppt ic ic-aplicar-todos">…</span>` |
| <img src="img/icones/desde-inicio.svg" width="22" alt=""> | Desde o Início | `<span class="btn-ppt ic ic-desde-inicio">…</span>` |
| <img src="img/icones/partilhar.svg" width="22" alt=""> | Partilhar | `<span class="btn-ppt ic ic-partilhar">…</span>` |
| <img src="img/icones/eliminar-diap.svg" width="22" alt=""> | Eliminar Diapositivo | `<span class="btn-ppt ic ic-eliminar-diap">…</span>` |
| <img src="img/icones/anular.svg" width="22" alt=""> | Anular (botão só com o ícone) | `<span class="btn-ppt ic ic-anular" role="img" aria-label="Anular"></span>` |
| <img src="img/icones/colar.svg" width="22" alt=""> | Colar (só ícone) | `<span class="btn-ppt ic ic-colar">…</span>` |
| <img src="img/icones/pincel.svg" width="22" alt=""> | Pincel de Formatação (só ícone) | `<span class="btn-ppt ic ic-pincel">…</span>` |
| <img src="img/icones/eliminar.svg" width="22" alt=""> | Eliminar (só ícone) | `<span class="btn-ppt ic ic-eliminar">…</span>` |
| <img src="img/icones/esquema.svg" width="22" alt=""> | Esquema | `<span class="btn-ppt ic ic-esquema">…</span>` |
| <img src="img/icones/ocultar.svg" width="22" alt=""> | Ocultar Diapositivo (só ícone) | `<span class="btn-ppt ic ic-ocultar">…</span>` |
| <img src="img/icones/tamanho.svg" width="22" alt=""> | Tamanho do Diapositivo | `<span class="btn-ppt ic ic-tamanho">…</span>` |
| <img src="img/icones/fundo.svg" width="22" alt=""> | Fundo | `<span class="btn-ppt ic ic-fundo">…</span>` |
| <img src="img/icones/tabela.svg" width="22" alt=""> | Tabela (só ícone) | `<span class="btn-ppt ic ic-tabela">…</span>` |
| <img src="img/icones/video.svg" width="22" alt=""> | Vídeo | `<span class="btn-ppt ic ic-video">…</span>` |
| <img src="img/icones/dispor.svg" width="22" alt=""> | Dispor | `<span class="btn-ppt ic ic-dispor">…</span>` |
| <img src="img/icones/balde.svg" width="22" alt=""> | Preenchimento da Forma (só ícone) | `<span class="btn-ppt ic ic-balde" role="img" aria-label="Preenchimento da Forma">▾</span>` |
| <img src="img/icones/caneta.svg" width="22" alt=""> | Contorno da Forma (só ícone) | `<span class="btn-ppt ic ic-caneta" role="img" aria-label="Contorno da Forma">▾</span>` |

Nos desenhos do friso (`.ppt-ferramentas`) usa-se o mesmo ícone sem `btn-ppt`, por exemplo `<span class="ic ic-formas">Formas</span>`.

**Ícone sozinho** (no meio de uma frase):

| Ícone | O que é | Como escrever no HTML |
|---|---|---|
| <img src="img/icones/onedrive.svg" width="22" alt=""> | nuvem do OneDrive | `<span class="ic-so ic-onedrive" role="img" aria-label="…"></span>` |
| <img src="img/icones/guardado.svg" width="22" alt=""> | “Guardado” (nuvem com visto) | `<span class="ic-so ic-guardado" role="img" aria-label="…"></span>` |
| <img src="img/icones/pesquisa.svg" width="22" alt=""> | caixa de pesquisa (lupa) | `<span class="ic-so ic-pesquisa" role="img" aria-label="…"></span>` |
| <img src="img/icones/alcas.svg" width="22" alt=""> | bolinhas dos cantos de uma imagem | `<span class="ic-so ic-alcas" role="img" aria-label="…"></span>` |

## Como publicar no GitHub Pages

1. Crie uma conta em [github.com](https://github.com) (se ainda não tiver).
2. Clique em **New repository**. Dê-lhe um nome, por exemplo `powerpoint-5ano`, escolha **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file** e arraste **todos** os ficheiros e pastas desta pasta (incluindo `css` e `js`). Clique em **Commit changes**.
4. Vá a **Settings → Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)` e clique em **Save**.
5. Ao fim de 1 ou 2 minutos, o site fica disponível em:
   `https://O-SEU-UTILIZADOR.github.io/powerpoint-5ano/`

Para alterar uma aula mais tarde: abra o ficheiro no GitHub, clique no lápis ✏️, faça a alteração e clique em **Commit changes**.

## Ver o site no computador antes de publicar

Basta abrir o `index.html` com duplo clique (no Edge ou no Chrome).
