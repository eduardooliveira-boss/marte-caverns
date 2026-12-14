# 🚀 Marte Caverns - Edição Remasterizada

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

**Marte Caverns** é um jogo arcade de exploração subterrânea desenvolvido em **HTML5 Canvas** e **JavaScript puro** (Vanilla JS), em um único arquivo auto-contido e otimizado para rodar diretamente no navegador (desktop e mobile) via **GitHub Pages**.

---

## 🎮 Sobre o Jogo

Você controla um astronauta explorando cavernas subterrâneas em Marte. Sua missão é coletar todos os cristais de energia de cada nível antes que seu suprimento de oxigênio acabe, desviando de drones de segurança que patrulham os túneis.

### ✨ Principais Recursos

* **Iluminação Dinâmica:** Lanterna direcional que acompanha o movimento do astronauta através das cavernas escuras.
* **Radar Tático (Minimapa):** Mapeamento em tempo real das áreas já exploradas e cristais descobertos.
* **IA de Perseguição:** Os drones patrulham o labirinto e entram em modo de alerta/perseguição ao avistar o jogador no mesmo corredor.
* **Áudio Procedural (Web Audio API):** Efeitos sonoros sintetizados em tempo real, sem necessidade de carregar arquivos `.mp3` ou `.wav` externos.
* **Gráficos Procedurais Otimizados:** Texturas rochosas em 2.5D pré-renderizadas em *offscreen canvas* para máxima fluidez (60 FPS).
* **Responsivo e Multiplataforma:** Suporte a teclado, D-Pad virtual na tela e gestos de deslize (*swipe*) em dispositivos móveis.
* **Recorde Local:** Salvamento automático da maior pontuação via `localStorage`.

---

## 🕹️ Como Jogar

### Controles

* **Teclado:** `Setas Direcionais` ou `W`, `A`, `S`, `D` para mover | `P` ou `ESC` para pausar.
* **Mobile / Touch:** Utilize o **D-Pad virtual** na parte inferior ou deslize o dedo (*swipe*) diretamente sobre a área do jogo.

### Elementos do Cenário

| Ícone | Elemento | Descrição |
| :---: | :--- | :--- |
| 💎 | **Cristal Marciano** | Concede `+100 pontos` e recarrega parte do seu **Oxigênio ($O_2$)**. |
| 🔴 | **Drone Patrulheiro** | Causa dano ao tocar. Acelera se avistar você em linha reta. |
| ⚡ | **Turbo** | Aumenta temporariamente a velocidade de movimento do astronauta. |
| 🛡 | **Escudo de Energia** | Protege contra 1 impacto de drone ou falta de oxigênio. |

---

## 🚀 Como Publicar no GitHub Pages

Por ser construído em um único arquivo sem dependências externas, o deploy é imediato:

1. Faça o upload do arquivo do jogo na raiz do seu repositório com o nome **`index.html`**.
2. No GitHub, acesse a aba **Settings** (Configurações) do repositório.
3. No menu lateral esquerdo, clique em **Pages**.
4. Em **Build and deployment > Branch**, selecione a branch **`main`** e a pasta **`/ (root)`**, depois clique em **Save**.
5. Aguarde alguns instantes e acesse o link gerado (`https://seu-usuario.github.io/seu-repositorio/`).

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Canvas API** (Renderização 2D, iluminação radial e *offscreen caching*)
* **Web Audio API** (Sintetizador de efeitos sonoros retro)
* **CSS3 Moderno** (Layout responsivo com `dvh`, Flexbox, Grid e animações)
* **JavaScript ES6+** (Geração procedural de labirintos via *Recursive Backtracker*, *Input Buffering* e *Screen Shake*)

---

## 📄 Licença

Este projeto é de código aberto e está disponível para estudo, modificação e compartilhamento.