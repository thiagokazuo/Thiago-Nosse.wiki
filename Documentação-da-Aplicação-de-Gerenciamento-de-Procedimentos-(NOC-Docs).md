Este é um sistema web desenvolvido em **Flask** para gerenciamento de procedimentos, com funcionalidades de autenticação de usuários, controle de permissões, CRUD de procedimentos, exportação de dados (CSV e PDF), e recuperação de senha via e-mail. O sistema foi projetado para ser seguro, eficiente e de fácil uso.

---

## Funcionalidades Principais

- **Autenticação de Usuários:**
  - Login e logout.
  - Registro de novos usuários com validação de senha.
  - Recuperação de senha via e-mail.
  - Controle de permissões (usuários comuns e administradores).

- **Gerenciamento de Procedimentos:**
  - Adicionar, editar, visualizar e excluir procedimentos.
  - Marcar/desmarcar procedimentos como favoritos.
  - Paginação e filtragem de procedimentos.
  - Exportação de procedimentos para **CSV** e **PDF**.

- **Segurança:**
  - Hash de senhas com **PBKDF2**.
  - Proteção de rotas com decoradores (`@login_required`, `@admin_required`).
  - Uso de tokens seguros para redefinição de senha.

- **Integração com E-mail:**
  - Envio de e-mails para redefinição de senha usando **Flask-Mail**.

---

## Tecnologias Utilizadas

- **Backend:**
  - Flask (Python)
  - SQLAlchemy (ORM)
  - Flask-Login (Autenticação)
  - Flask-Mail (Envio de e-mails)
  - WeasyPrint (Geração de PDFs)
  - itsdangerous (Tokens seguros)

- **Frontend:**
  - HTML, CSS, JavaScript (para templates e interatividade)

- **Ferramentas:**
  - Flask-Migrate (Migrações de banco de dados)
  - dotenv (Gerenciamento de variáveis de ambiente)

---

## Como Executar o Projeto

Este projeto é **código fechado** (Closed Source), o que significa que o código-fonte não está disponível para uso ou modificação por terceiros. Se você tem acesso ao código, siga as instruções abaixo para executá-lo localmente:

1. **Instale as dependências:**
   Certifique-se de ter o Python instalado e execute:
   ```bash```
   pip install -r requirements.txt


2. **Configure as variáveis de ambiente:**
   Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

   ```plaintext
   SQLALCHEMY_DATABASE_URI=sqlite:///database.db
   SECRET_KEY=sua_chave_secreta
   MAIL_SERVER=smtp.gmail.com
   MAIL_PORT=587
   MAIL_USE_TLS=True
   MAIL_USERNAME=seu_email@gmail.com
   MAIL_PASSWORD=sua_senha
   SECURITY_PASSWORD_SALT=digite_algo

3. **Execute o aplicativo:**
    ```plaintext
   python app.py

4. **Acesse o sistema**
  Abra o navegador e acesse:
  http://localhost:5000




## Estrutura do Projeto
    
    .
    ├── app.py                  # Arquivo principal da aplicação
    ├── requirements.txt        # Dependências do projeto
    ├── .env                    # Variáveis de ambiente
    ├── migrations/             # Migrações do banco de dados
    ├── templates/              # Templates HTML
    │   ├── login.html
    │   ├── register.html
    │   ├── index.html
    │   ├── add_procedure.html
    │   ├── edit_procedure.html
    │   ├── procedure.html
    │   ├── favorites.html
    │   ├── forgot_password.html
    │   ├── reset_password.html
    │   └── procedure_pdf.html
    └── database.db             # Banco de dados SQLite


## Licença de Código Fechado (Closed Source License)

    Este projeto é protegido por uma Licença de Código Fechado. Isso significa que o código-fonte não está disponível para uso, distribuição ou modificação por terceiros. Todos os direitos sobre o código são reservados ao proprietário do projeto.

    Termos da Licença:
    Propriedade Intelectual:

    O código-fonte é de propriedade exclusiva do autor e não pode ser compartilhado, copiado ou distribuído sem autorização expressa.

    Uso Proibido:

    Qualquer uso não autorizado do código, incluindo reprodução, modificação ou distribuição, é estritamente proibido.

    Consequências de Violação:

    A violação desta licença pode resultar em ações legais, incluindo, mas não se limitando a, multas e processos judiciais.

Contato:

Para solicitar permissão de uso ou obter mais informações, entre em contato com o proprietário do projeto.

Contato
Se você tiver alguma dúvida ou precisar de suporte relacionado a este projeto, entre em contato:

E-mail: [thiagotabata2012@gmail.com]

LinkedIn: [https://www.linkedin.com/in/thiago-nosse/]


Este projeto foi desenvolvido com o objetivo de fornecer uma solução segura e eficiente para gerenciamento de procedimentos. Agradecemos o seu interesse e compreensão em relação à política de código fechado.

Copy

### Como usar:
1. Copie o conteúdo acima.
2. Crie um arquivo chamado `README.md` na raiz do seu repositório.
3. Cole o conteúdo no arquivo.
4. Substitua os placeholders (como `[thiagotabata2012@gmail.com]`, `[https://www.linkedin.com/in/thiago-nosse/]`, etc.) pelas suas informações reais.

Pronto! Seu repositório agora terá uma documentação completa e profissional. 😊
