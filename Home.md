**Formatando a documentação**

A solicitação do usuário é para formatar a documentação de modo que ele possa copiar e colar diretamente, sem complicações. Parece que a melhor abordagem seria fornecer tudo em markdown simples, sem tags HTML ou de código, permitindo uma cópia direta. No entanto, deixa claro que o uso de "code fences" no markdown pode ser uma boa ideia para amostras de código, mas não para o texto geral. Vou garantir que o formato permita fácil reutilização na wiki do GitHub.


Pensou por 4 segundos


## Página Inicial

Esta documentação descreve a **Página Inicial** (`index.html`) do projeto, pronta para uso em um Wiki do GitHub.

---

## Visão Geral

Página landing responsiva em Português (pt-BR) com tema `modern`, vídeo de fundo, sidebar fixa, cards de navegação e alternância claro/escuro.

---

## Estrutura de Pastas

```
projeto/
├─ Tela Inicial/
│  └─ html/
│     └─ TelaInicial.html
├─ Tela Educacao/
│  └─ HTML/
│     └─ educacao.html
├─ Sobre/
│  └─ html/
│     └─ sobre.html
├─ css/
│  └─ index.css
├─ js/
│  └─ teste.js
├─ video.mp4
├─ logo.png
└─ index.html
```

---

## Dependências Externas

Carregadas no `<head>` via CDN:

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css" />
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css" />
<link rel="stylesheet" href="https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css" />
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">
```

* **Meyer Reset CSS**: normaliza estilos.
* **Font Awesome 5.15.4**: ícones via `<i class="fas …">`.
* **Boxicons 2.1.4**: ícones alternativos.
* **Google Fonts (Cairo)**: família tipográfica.

---

## `index.html`

```html
<!DOCTYPE html>
<html lang="pt-BR" data-theme="modern">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Página Inicial</title>
  <!-- Reset, ícones e fonte -->
  <link rel="stylesheet" href="…/reset.min.css" />
  <link rel="stylesheet" href="…/font-awesome.min.css" />
  <link rel="stylesheet" href="…/boxicons.min.css" />
  <link href="https://fonts.googleapis.com/css2?family=Cairo&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="../css/index.css">
  <style>
    /* Ícones dentro de .status */
    .status i, .status svg {
      font-size: 3rem;
      margin-bottom: 10px;
      color: var(--clr-highlight);
    }
  </style>
</head>
<body>

  <!-- Sidebar Superior -->
  <div class="top-sidebar">
    <div class="top-sidebar-content">
      <div class="logo"><div class="cross"></div></div>
      <div class="menu">
        <ul>
          <li><a href="…/TelaInicial.html"><i class="fas fa-home"></i> Página Inicial</a></li>
          <li><a href="…/educacao.html"><i class="fas fa-apple-alt"></i> Dietas</a></li>
          <li><a href="…/educacao.html"><i class="fas fa-dumbbell"></i> Treinos</a></li>
          <li><a href="…/nova.html"><i class="fas fa-book"></i> Educação</a></li>
        </ul>
      </div>
      <div class="top-switch-profile">
        <div class="switch">
          <i class="fas fa-sun"></i>
          <span class="switch__track"></span>
          <i class="fas fa-moon"></i>
        </div>
        <div class="profile-icon">
          <i class="fas fa-user-circle"></i>
        </div>
      </div>
      <div class="menu-toggle top-toggle">
        <i class="fas fa-bars"></i>
      </div>
    </div>
  </div>

  <!-- Vídeo de Fundo -->
  <div class="bg-video-wrapper">
    <video class="bg-video" autoplay muted loop playsinline>
      <source src="../video.mp4" type="video/mp4">
      Seu navegador não suporta vídeo em background.
    </video>
  </div>

  <!-- Loader -->
  <div class="loading loading--hide">
    <i class="fa fa-spinner loading__spinner"></i>
  </div>

  <!-- Conteúdo Principal -->
  <div class="container">
    <div class="imagem">
      <img src="../logo.png" alt="Logo do Site">
    </div>
    <div class="text">
      <div class="summary">
        <p>
          Bem-vindo ao nosso site! Aqui você encontrará conteúdos exclusivos sobre saúde, bem-estar e educação.
          Nossa missão é oferecer informações confiáveis e recursos úteis para o seu dia a dia.
        </p>
      </div>
    </div>
    <div class="cards-container">
      <section class="status">
        <i class="fas fa-chart-bar"></i>
        <h2>Gráfico</h2>
        <p>Visualize seus dados e progresso.</p>
        <a href="…/sobre.html"><button>Ver Mais</button></a>
      </section>
      <section class="status">
        <i class="fas fa-running"></i>
        <h2>Esporte</h2>
        <p>Encontre dicas e informações sobre atividades físicas.</p>
        <a href="…/sobre.html"><button>Descobrir</button></a>
      </section>
      <section class="status">
        <i class="fas fa-book-open"></i>
        <h2>Educação</h2>
        <p>Acesse conteúdos educativos e informativos.</p>
        <a href="…/sobre.html"><button>Aprender</button></a>
      </section>
      <section class="status">
        <i class="fas fa-shopping-cart"></i>
        <h2>Loja</h2>
        <p>Confira nossos produtos e ofertas.</p>
        <a href="…/sobre.html"><button>Comprar</button></a>
      </section>
    </div>
  </div>

  <script src="../js/teste.js"></script>
</body>
</html>
```

### Seções principais

1. **Sidebar Superior** (`.top-sidebar`):

   * Logo, menu de navegação, alternância claro/escuro e ícone de perfil.
2. **Vídeo de Fundo** (`.bg-video-wrapper`): vídeo cobrindo toda a tela.
3. **Loader** (`.loading`): spinner de carregamento oculto por padrão.
4. **Conteúdo** (`.container`): logo, texto de boas-vindas e cards interativos.

---

## CSS (`css/index.css`)

```css
[data-theme="modern"] {
  --clr-background: #F0F0F0;
  --clr-font: #222222;
  --clr-sidebar: #0099CC;
  --clr-sidebar-hover: #33CC66;
  --clr-navbar: #FFFFFF;
  --clr-navbar-text: #0099CC;
  --clr-button: #33CC66;
  --clr-button-text: #FFFFFF;
  --clr-highlight: #0099CC;
  --clr-graph-lines: #33CC66;
  --clr-graph-points: #0099CC;
  --clr-shadow: rgba(0,0,0,0.1);
  /* …outras variáveis… */
}

/* Sidebar Superior */
.top-sidebar {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 60px;
  background-color: var(--clr-navbar);
  box-shadow: var(--clr-shadow);
  z-index: 5;
  display: flex; align-items: center;
  padding: 0 20px;
}

/* Vídeo de Fundo */
.bg-video {
  object-fit: cover;
  width: 100%; height: 100vh;
  position: fixed; top: 0; left: 0;
  z-index: -1;
}

/* Container Principal */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 100px 20px 20px;
  text-align: center;
}

/* Cards */
.cards-container {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
  gap: 1rem;
}
.status {
  background: #fff;
  padding: 1.5rem;
  border-radius: 0.5rem;
  box-shadow: var(--clr-shadow);
}
.status button {
  margin-top: 1rem;
  background-color: var(--clr-button);
  color: var(--clr-button-text);
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
  cursor: pointer;
}
```

---

## JavaScript (`js/teste.js`)

Implementar:

```js
// Alterna tema claro/escuro
const switchToggle = document.querySelector('.switch');
switchToggle.addEventListener('click', () => {
  const html = document.documentElement;
  html.dataset.theme = html.dataset.theme === 'modern' ? 'dark' : 'modern';
});

// Toggle menu em telas pequenas
const menuToggle = document.querySelector('.menu-toggle');
const menu = document.querySelector('.menu');
menuToggle.addEventListener('click', () => {
  menu.classList.toggle('active');
});

// Redirecionamento de perfil
const profileIcon = document.querySelector('.profile-icon');
profileIcon.addEventListener('click', () => {
  const isLogged = sessionStorage.getItem('isLogged');
  if (isLogged) {
    window.location.href = '/perfil.html';
  } else {
    window.location.href = '/login.html';
  }
});
```

---

## Personalização e Extensões

* **Novo tema**: criar `[data-theme="dark"]` com variáveis ajustadas.
* **Novas seções**: replicar `<section class="status">…</section>`.
* **Acessibilidade**: adicionar `aria-label` em botões e ícones.
* **Internacionalização**: usar atributos `data-i18n` e JSON de traduções.

---

## Como Contribuir

1. Fork este repositório.
2. Crie branch `feature/nome-da-feature`.
3. Edite `index.html`, `css/index.css` ou `js/teste.js`.
4. Abra Pull Request descrevendo a mudança.
