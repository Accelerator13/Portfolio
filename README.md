# Portfólio — Alexandre Pereira de Paula

Meu portfólio pessoal: quem sou, o que estudo e os projetos que já construí.

🔗 **Ver online:** https://portfolio-alexande051198.netlify.app

---

## 🛠️ Tecnologias

Feito **sem frameworks**, só com a base da web, para praticar os fundamentos:

- **HTML5** semântico
- **CSS3**: variáveis, Grid, Flexbox, `clamp()` para tipografia fluida, media queries
- **JavaScript** puro (sem bibliotecas)
- **Font Awesome** (ícones) e **Google Fonts** (Sora e Space Mono)
- Deploy na **Netlify**

## ✨ O que tem de interessante no código

Tudo em `script.js`, escrito à mão:

- **Constelação de partículas** em `<canvas>` no topo da página, que se afastam do mouse. A animação pausa quando o topo sai da tela, para economizar CPU.
- **Efeito de digitação** alternando frases no subtítulo.
- **Cursor personalizado** que segue o mouse com suavização (interpolação linear) e cresce sobre links.
- **Animações ao rolar** com `IntersectionObserver` (elementos surgem ao entrar na tela).
- **Contadores animados** com *easing* na seção "Sobre".
- **Inclinação 3D** nos cards, calculada a partir da posição do mouse.
- **Menu que destaca a seção atual** enquanto você rola.
- **Barra de progresso** de leitura no topo.

## ♿ Acessibilidade e desempenho

- Quem ativa **"reduzir movimento"** no sistema (`prefers-reduced-motion`) recebe a página sem partículas, cursor animado, digitação ou inclinação.
- Em telas de toque o cursor personalizado e a inclinação 3D são desativados.
- Foco visível para quem navega pelo teclado.
- Layout responsivo do celular ao desktop.

## 📂 Estrutura

```text
Portfolio/
 ├── index.html   # Conteúdo e estrutura da página
 ├── style.css    # Estilos, layout e responsividade
 ├── script.js    # Interações e animações
 ├── perfil.jpg   # Foto de perfil
 └── projetos/    # Capturas de tela dos projetos (.webp)
```

## 💻 Como rodar

Não precisa instalar nada: clone o repositório e abra o `index.html` no navegador.

```bash
git clone https://github.com/Accelerator13/Portfolio.git
```

## 📫 Contato

- LinkedIn: [alexandre-pereira-3a41b81a2](https://www.linkedin.com/in/alexandre-pereira-3a41b81a2)
- GitHub: [Accelerator13](https://github.com/Accelerator13)
- E-mail: alexandregrande782@gmail.com
