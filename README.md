# Portfólio — Alexandre Pereira de Paula

Meu portfólio pessoal: quem sou, o que estudo e os projetos que já construí. Em **português e inglês**.

🔗 **Ver online:** https://portfolio-alexande051198.netlify.app

---

## 🛠️ Tecnologias

Feito **sem frameworks**, só com a base da web, para praticar os fundamentos:

- **HTML5** semântico
- **CSS3**: variáveis, Grid, Flexbox, `clamp()` para tipografia fluida, media queries
- **JavaScript** puro (sem bibliotecas)
- Ícones em **SVG** dentro do próprio HTML (desenhos do Font Awesome Free, CC BY 4.0), sem carregar arquivos externos
- **Google Fonts** (Sora e Space Mono)
- Deploy e formulário de contato na **Netlify**

## ✨ O que tem de interessante no código

Tudo em `script.js`, escrito à mão:

- **Dois idiomas (PT/EN)**: cada texto existe nas duas línguas e o CSS mostra só a ativa. A escolha fica salva, e quem usa o navegador em outra língua já entra em inglês.
- **Constelação de partículas** em `<canvas>` no topo da página, que se afastam do mouse. A animação pausa quando o topo sai da tela, para economizar CPU.
- **Efeito de digitação** alternando frases no subtítulo (nos dois idiomas).
- **Cursor personalizado** que segue o mouse com suavização (interpolação linear) e cresce sobre links.
- **Animações ao rolar** com `IntersectionObserver`.
- **Contadores animados** com *easing* na seção "Sobre".
- **Inclinação 3D** nos cards, calculada a partir da posição do mouse.
- **Menu que destaca a seção atual** e **barra de progresso** de leitura.
- **Formulário de contato** (Netlify Forms) enviado sem recarregar a página, com proteção contra spam (*honeypot*). Se o JavaScript falhar, ele ainda funciona do jeito tradicional.

## 📄 Páginas

| Página | Conteúdo |
|---|---|
| `index.html` | Página principal |
| `orcamento.html` | Estudo de caso do Sistema de Orçamentos com IA |
| `obrigado.html` | Confirmação de envio do formulário |

## ♿ Acessibilidade e desempenho

- Quem ativa **"reduzir movimento"** no sistema (`prefers-reduced-motion`) recebe a página sem partículas, cursor animado, digitação ou inclinação.
- Em telas de toque o cursor personalizado e a inclinação 3D são desativados.
- Foco visível para quem navega pelo teclado e textos alternativos nas imagens.
- Imagens dos projetos em `.webp`, carregadas só quando aparecem na tela.

## 📂 Estrutura

```text
Portfolio/
 ├── index.html      # Página principal
 ├── orcamento.html  # Estudo de caso
 ├── obrigado.html   # Página após enviar o formulário
 ├── style.css       # Estilos, layout e responsividade
 ├── script.js       # Interações, animações, idioma e formulário
 ├── perfil.jpg      # Foto de perfil
 └── projetos/       # Capturas de tela dos projetos (.webp)
```

## 💻 Como rodar

Não precisa instalar nada: clone o repositório e abra o `index.html` no navegador.

```bash
git clone https://github.com/Accelerator13/Portfolio.git
```

> O formulário de contato só envia de verdade quando o site está publicado na Netlify.

## 📫 Contato

- LinkedIn: [alexandre-pereira-3a41b81a2](https://www.linkedin.com/in/alexandre-pereira-3a41b81a2)
- GitHub: [Accelerator13](https://github.com/Accelerator13)
- E-mail: alexandregrande782@gmail.com
