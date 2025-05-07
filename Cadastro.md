 Página de Cadastro
Esta é a página de Cadastro de Usuário do sistema. Ela permite que novos usuários insiram suas informações pessoais para criar uma conta.

📁 Estrutura de Diretórios
plaintext
Copiar
Editar
├── index.html                 # Página de cadastro (este arquivo)
├── css/
│   └── cadastro.css           # Estilos específicos do formulário de cadastro
├── js/
│   └── cadastro.js            # Script JS para funcionalidades como toggle de tema e menu
├── php/
│   └── cadastro.php           # Script backend para processar e armazenar os dados do formulário

✅ Funcionalidade
Permite que o usuário insira nome, e-mail, senha, data de nascimento, gênero, altura e peso.

Os dados são enviados via POST para um arquivo PHP que cuidará do backend (cadastro.php).

Há validação básica usando required no HTML.

Interface com tema moderno e suporte a troca de tema (claro/escuro).

🌐 Tecnologias Utilizadas
HTML5 para marcação da página.

CSS3 (via cadastro.css e reset de estilo do Meyer).

Font Awesome e Boxicons para ícones visuais.

Google Fonts (Cairo).

JavaScript (arquivo cadastro.js) para a lógica da interface, como menu toggle e tema.

📦 Dependências
Incluídas via CDN:

Font Awesome 5.15.4

Boxicons 2.1.4

Reset CSS (Meyer)

Google Fonts (Cairo)

kit.fontawesome.com/a076d05399.js

🧩 Componentes da Página
🔗 Menu Lateral (.sidebar)
Ícones com texto: Página Inicial, Dashboard, Registros, Dietas, Treinos

Alternância de tema (ícones de Sol e Lua)

📝 Formulário de Cadastro (.form)
Campos:

Nome (text)

Email (email)

Senha (password)

Data de nascimento (date)

Gênero (select: masculino, feminino, outro, prefiro não dizer)

Altura (number, com step de 0.01 e limites de 0.50 a 2.50m)

Peso (number)

🔒 Requisitos de Validação
Todos os campos possuem required.

altura está restrita de 0.50 a 2.50.

email exige formato válido.

senha deve ser preenchida.

🛠️ Melhorias Futuras
Adicionar validação mais avançada via JavaScript.

Implementar mensagens de erro/validação visuais.

Melhorar acessibilidade (uso de label, foco, e navegação via teclado).

Adicionar confirmação de senha.

Proteger contra injeções no cadastro.php.