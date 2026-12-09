# 🌳 Arboriza DUA — Monte a Árvore (Clica e Arrasta)

Jogo educativo interativo e multissensorial desenvolvido para o ensino das partes da planta (**Flor, Folha, Maçã, Caule e Raiz**), projetado sob os princípios do **Desenho Universal para a Aprendizagem (DUA)** para apresentação em feiras de educação inclusiva e uso em sala de aula.

## 🎯 Pilares do Desenho Universal para a Aprendizagem (DUA)

O projeto oferece múltiplas formas de **representação**, **ação/expressão** e **engajamento**, garantindo autonomia para estudantes com deficiência visual, surdos, neurodivergentes ou com mobilidade reduzida:

* **Datilologia em Libras:** Cada peça exibe a soletração completa da palavra no alfabeto manual vetorial (`F-L-O-R`, `F-O-L-H-A`, `M-A-Ç-Ã`, `C-A-U-L-E` e `R-A-I-Z`) com apoio tipográfico.
* **Áudio de Descrição em 3 Camadas:**
  1. Síntese de voz nativa em Português do Brasil (`pt-BR`) via *Web Speech API*.
  2. Fallback automático em áudio HTML5 TTS para compatibilidade com *WebViews* em dispositivos Android.
  3. Timbres musicais exclusivos gerados via *Web Audio API* para diferenciar cada parte da árvore mesmo em ambientes offline.
* **Suporte a Leitores de Tela e Legendas ao Vivo:** Regiões `aria-live` compatíveis com TalkBack e NVDA, acompanhadas de legenda visual sincronizada na tela.
* **Modo de Alto Contraste:** Alternância instantânea para paleta de alto contraste adaptada para baixa visão, ajustando inclusive os traços das ilustrações e da datilologia em Libras.
* **Interação Híbrida:**
  * **Arrastar e soltar** direto com mouse ou tela sensível ao toque (com encaixe magnético por aproximação).
  * **Modo de dois toques** (seleciona a peça e toca no espaço correspondente da árvore).
  * **Navegação 100% por teclado** (`Tab`, `Enter`, `Espaço` e `Esc`).

## 🧩 Mecânica do Jogo

* O jogador deve montar a árvore posicionando **11 elementos** em suas respectivas sombras: **3 Flores**, **3 Folhas**, **3 Maçãs**, **1 Caule** e **1 Raiz**.
* As peças repetidas possuem contadores dinâmicos (`×3` → `×2` → `×1` → `✓`) que atualizam em tempo real a cada acerto.
* Feedback sonoro imediato para seleção, encaixe correto e tentativa incorreta, culminando em uma celebração visual com chuva de confetes em *Canvas* ao completar a árvore.
* Layout responsivo sem barra de rolagem (`100dvh`), mantendo todas as peças visíveis ao lado da árvore tanto em smartphones quanto em computadores ou lousas digitais.

## 🛠️ Tecnologias Utilizadas

* **HTML5 Semântico e ARIA** (estrutura acessível e regiões dinâmicas)
* **CSS3** (layout responsivo em grid/flex, variáveis de tema e modo de alto contraste)
* **JavaScript (ES6+)** (lógica de arraste via *Pointer Events*, gerenciamento de estado e partículas em *Canvas*)
* **SVG Inline** (ilustrações vetoriais da árvore, peças e configurações de mão em Libras)
* **Web Speech API & Web Audio API** (narração e sintetização sonora sem dependências externas)

## 🚀 Como Executar

O projeto foi construído em arquivo único e autocontido, sem necessidade de instalação de dependências, servidores ou ferramentas de build:

1. Baixe ou clone este repositório.
2. Abra o arquivo `monte_a_arvore.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari ou navegadores móveis).

## ✍️ Autor

Desenvolvido por **P. T. L. Melo**.
