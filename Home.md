## Visão Geral do Projeto

O **HealthPal** é uma aplicação web voltada à promoção da saúde e do bem-estar, projetada para auxiliar usuários no gerenciamento de atividades físicas, alimentação e indicadores de saúde como o IMC. O sistema também oferece funcionalidades educativas e um painel administrativo para controle de conteúdo e usuários.

A ideia central do projeto é permitir que o usuário monitore seu progresso de forma intuitiva e visual, além de oferecer conteúdos personalizados de acordo com seus registros. Com uma interface amigável e moderna, o sistema visa promover hábitos saudáveis e facilitar o autocuidado.

O sistema foi desenvolvido com uma arquitetura modular, separando as páginas e funcionalidades em pastas organizadas por sprint e por área do sistema, o que favorece a manutenção e escalabilidade.

---

## Tecnologias Utilizadas

O desenvolvimento do HealthPal integrou diversas tecnologias modernas:

**Frontend:**

* HTML5 e CSS3: utilizados para estruturação e estilização das páginas.
* JavaScript: scripts para validações, interações dinâmicas e carregamento de conteúdo assíncrono.
* ApexCharts.js: biblioteca de gráficos utilizada na dashboard para visualização dos dados de progresso do usuário.
* Font Awesome: ícones utilizados em toda a aplicação.
* Google Fonts: tipografias modernas e legíveis.

**Backend:**

* PHP: manipulação de dados, autenticação, requisições ao banco e segurança básica.

**Banco de Dados:**

* MySQL: estrutura relacional para armazenar dados de usuários, registros de atividades, alimentos, entre outros.
* SQL Trigger: `TriggerUsuarioCalculaIMC.sql` calcula o IMC automaticamente ao registrar um novo usuário.

**Outros:**

* Reset CSS (Meyer): utilizado para normalizar o estilo em todos os navegadores.
* Organização modular em pastas por sprint e por área funcional.
---

## Tecnologias Utilizadas

O desenvolvimento do HealthPal integrou diversas tecnologias modernas:

**Frontend:**

* HTML5 e CSS3: utilizados para estruturação e estilização das páginas.
* JavaScript: scripts para validações, interações dinâmicas e carregamento de conteúdo assíncrono.
* ApexCharts.js: biblioteca de gráficos utilizada na dashboard para visualização dos dados de progresso do usuário.
* Font Awesome: ícones utilizados em toda a aplicação.
* Google Fonts: tipografias modernas e legíveis.

**Backend:**

* PHP: manipulação de dados, autenticação, requisições ao banco e segurança básica.

**Banco de Dados:**

* MySQL: estrutura relacional para armazenar dados de usuários, registros de atividades, alimentos, entre outros.
* SQL Trigger: `TriggerUsuarioCalculaIMC.sql` calcula o IMC automaticamente ao registrar um novo usuário.

**Outros:**

* Reset CSS (Meyer): utilizado para normalizar o estilo em todos os navegadores.
* Organização modular em pastas por sprint e por área funcional.

---

## Tecnologias e Funcionalidades Avançadas em CSS, JS e PHP

Este capítulo aprofunda o uso das tecnologias aplicadas especificamente às funcionalidades interativas e visuais, como modo escuro, manipulação de DOM e lógica de backend.

### CSS Avançado

O projeto faz uso de diversas técnicas modernas de CSS:

* **Modo Escuro:** O modo escuro é implementado com classes condicionais. O CSS alterna variáveis de cor dependendo da presença da classe `dark-mode` no `body`.

```css
body {
  background-color: #ffffff;
  color: #000000;
}

body.dark-mode {
  background-color: #1e1e1e;
  color: #ffffff;
}
```

* **Media Queries:** Para responsividade em diversos dispositivos.

```css
@media (max-width: 768px) {
  .container {
    flex-direction: column;
  }
}
```

* **Transições suaves:** Melhoram a experiência ao alternar temas.

```css
body {
  transition: background-color 0.3s, color 0.3s;
}
```

### JavaScript (JS)

O JavaScript desempenha papel essencial no dinamismo e interatividade do sistema:

* **Modo Escuro (Dark Mode):**

```javascript
const toggle = document.getElementById('dark-mode-toggle');
toggle.addEventListener('click', () => {
  document.body.classList.toggle('dark-mode');
});
```

* **Validação de Formulários:**

```javascript
function validarCadastro() {
  const nome = document.getElementById('nome').value;
  if (nome.trim() === '') {
    alert('Nome é obrigatório');
    return false;
  }
  return true;
}
```

* **Atualização Dinâmica de Gráficos com ApexCharts:**

```javascript
function atualizarGrafico(dados) {
  chart.updateSeries([{
    data: dados
  }]);
}
```

* **Manipulação do DOM para feedback ao usuário:**

```javascript
function mostrarMensagem(msg) {
  document.getElementById('mensagem').innerText = msg;
}
```

### PHP

O PHP é utilizado no backend principalmente para autenticação, armazenamento de dados e controle de sessões:

* **Login Seguro com Sessões:**

```php
session_start();
if ($_POST['email'] && $_POST['senha']) {
  // busca no banco e validação
  $_SESSION['email'] = $_POST['email'];
  header('Location: ../Dasboard/html/dashboard.html');
}
```

* **Gravação de Registros (ex: alimentação):**

```php
include('../conexao.php');
$alimento = $_POST['alimento'];
$query = "INSERT INTO registros_alimentacao (alimento) VALUES ('$alimento')";
mysqli_query($conexao, $query);
```

* **Trigger SQL integrada:**
  O PHP insere dados no banco que são automaticamente tratados pela trigger que calcula o IMC.

Essa combinação entre as tecnologias permite que o sistema seja fluido, responsivo, acessível e seguro, com boa experiência de usuário e fácil manutenção para os desenvolvedores.

---

## Estrutura de Pastas

```
HealthPal/
├── SPRINT4/
│   ├── Cadastro/
│   │   ├── css/
│   │   ├── html/
│   │   ├── js/
│   │   └── php/
│   ├── Dasboard/
│   │   ├── css/
│   │   ├── html/
│   │   ├── js/
│   │   └── php/
│   ├── Login/
│   │   ├── css/
│   │   ├── html/
│   │   ├── js/
│   │   └── php/
│   ├── Perfil/
│   │   ├── css/
│   │   ├── html/
│   │   ├── js/
│   │   └── php/
│   ├── Sobre/
│   │   ├── css/
│   │   ├── html/
│   │   └── js/
│   ├── Tela Educacao/
│   │   ├── CSS/
│   │   ├── HTML/
│   │   └── JS/
│   ├── Tela Inicial/
│   │   ├── css/
│   │   ├── html/
│   │   └── js/
│   ├── Tela intermediaria/
│   │   ├── css/
│   │   ├── html/
│   │   └── js/
│   ├── telaCalculadora/
│   │   ├── css/
│   │   ├── html/
│   │   └── js/
│   └── telaRegistros/
│       ├── css/
│       ├── html/
│       ├── js/
│       └── php/
├── SQL/
│   ├── create.sql
│   ├── inserts.sql
│   └── TriggerUsuarioCalculaIMC.sql
└── Verificar/
    └── verificar_sessao.php
```
---



## Páginas do Sistema

### Tela Inicial

**Local:** `SPRINT4/Tela Inicial/html/TelaInicial.html`

É a primeira página que o usuário visualiza ao acessar o sistema. Apresenta o nome do sistema, uma introdução visual com imagens e vídeos sobre o propósito do HealthPal. Inclui chamadas para login ou cadastro. Possui design moderno e adaptado a dispositivos móveis.

### Login

**Local:** `SPRINT4/Login/html/login.html`

Permite que o usuário autentique sua conta informando e-mail e senha. Há validação de campos no frontend, bem como autenticação no backend via PHP. Em caso de erro, mensagens são exibidas dinamicamente ao usuário. O uso de sessões é feito após o login.

### Cadastro

**Local:** `SPRINT4/Cadastro/html/cadastro.html`

Formulário completo para criação de conta. Solicita dados como nome, idade, altura, peso e e-mail. Após o cadastro, o sistema ativa a trigger SQL para cálculo automático do IMC do usuário.

### Tela Intermediária (Login/Cadastro)

**Local:** `SPRINT4/Tela intermediaria/html/telaLoginCadastro.html`

Oferece a escolha entre fazer login ou se cadastrar. Ideal para orientar usuários novos e recorrentes. Apresenta uma interface amigável com ícones e transições suaves.

### Dashboard

**Local:** `SPRINT4/Dasboard/html/dashboard.html`

Página analítica com gráficos gerados por ApexCharts que mostram o progresso do usuário em relação a alimentação, atividade física e IMC. Os dados são recuperados do banco e exibidos dinamicamente.

### Perfil

**Local:** `SPRINT4/Perfil/html/perfil.html`

Permite ao usuário visualizar e editar seus dados pessoais, como nome, idade, altura e peso. Alterações atualizam os dados diretamente no banco. A interface é limpa e informativa.

### Registros (Atividades e Alimentação)

**Local:** `SPRINT4/telaRegistros/html/`

Contém duas páginas:

* `telaRegistros.html`: registros de atividades físicas
* `registros_alimentacao.html`: alimentação e humor

Ambas permitem entradas manuais por parte do usuário, com dados salvos no banco via requisições PHP. A interface incentiva o uso contínuo por meio de botões acessíveis e feedback imediato.

### Calculadora de Feedback

**Local:** `SPRINT4/telaCalculadora/html/telaCalculadora.html`

Baseando-se nos registros do usuário, oferece feedbacks personalizados sobre o progresso geral. Ajuda o usuário a tomar decisões saudáveis a partir de recomendações geradas de forma automatizada.

### Educação

**Local:** `SPRINT4/Tela Educacao/HTML/nova.html`

Traz conteúdos sobre alimentação, saúde mental, exercícios e bem-estar. Apresenta textos, vídeos e listas organizadas por categorias, com foco em educação continuada.

### Sobre

**Local:** `SPRINT4/Sobre/html/sobre.html`

Explica o propósito e os objetivos do projeto HealthPal. Inclui informações sobre a equipe desenvolvedora e visão do produto.

### Painel Administrativo

**Local:** `SPRINT4/telaAdmin/html/`

Duas páginas principais:

* `usuarios.html`: gerencia usuários (visualizar, editar, excluir)
* `artigos.html`: publica novos conteúdos educativos

Essas páginas são acessadas apenas por administradores autenticados e fazem uso extensivo de PHP para interações com o banco.

---

## Estrutura do Banco de Dados

A base de dados está definida nos arquivos `create.sql` e `inserts.sql`. Possui tabelas como `usuarios`, `registros`, `alimentos`, `atividades`, entre outras.

O arquivo `TriggerUsuarioCalculaIMC.sql` implementa uma trigger que calcula o IMC automaticamente toda vez que um novo usuário é inserido, garantindo consistência no dado.

---

## Segurança e Sessões

As sessões PHP são utilizadas para garantir que apenas usuários autenticados acessem páginas protegidas. O arquivo `verificar_sessao.php` controla o acesso das páginas internas e administrativas.

Recomenda-se que as senhas armazenadas no banco passem por um processo de hashing seguro (como `password_hash`), embora isso não esteja claramente implementado no código fornecido.

---

## Considerações Finais

O projeto HealthPal demonstra uma boa separação de responsabilidades, com foco em usabilidade, educação e apoio ao estilo de vida saudável. A estrutura modular do código e o uso de tecnologias populares tornam o projeto acessível a novos colaboradores e facilmente escalável.

Essa wiki pode ser expandida no futuro com seções sobre testes, deploy, roadmap e contribuições da comunidade.


## Como Contribuir

1. Fork este repositório.
2. Crie branch `feature/nome-da-feature`.
3. Edite `index.html`, `css/index.css` ou `js/teste.js`.
4. Abra Pull Request descrevendo a mudança.
