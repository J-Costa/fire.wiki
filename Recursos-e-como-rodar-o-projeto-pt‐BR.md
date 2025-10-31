[For Wiki in (EN)](https://github.com/J-Costa/fire/wiki/Resources-and-how-to-run-project-EN)

---

### Stack e recursos utilizados no projeto:
- Ruby: 3.4.3
- Rails: 8.0.2
- Autenticação: gem [Devise](https://github.com/heartcombo/devise)
- Javascript: Antes era o [~Alpine.js~](https://alpinejs.dev/), porém atualizamos para o [Stimulus](https://stimulus.hotwired.dev/)
- CSS: [Tailwind CSS v3](https://v3.tailwindcss.com/docs/installation)
- HTML Components: [HyperUi](https://www.hyperui.dev/)
- Banco de dados: PostgreSQL 16.9 via container local e devcontainers, em Prod, no Heroku, 16.6 via add-on essential-0
- Hospedagem: Heroku basic Dynos e add-on de PostgreSQL, via bônus de [Github Student](https://education.github.com/pack?sort=newest&tag=Cloud)
- Domínio: [Locaweb](https://www.locaweb.com.br/registro-de-dominio-web/), aquisição por 1 ano do URL `kryptontreinamentos.com.br`.
- Nuvem: [AWS S3](https://aws.amazon.com/pt/s3/?did=ft_card&trk=ft_card) para armazenamento dos blobs do active storage em Prod.
- Envio de e-mails: [Mailjet](https://www.mailjet.com/pricing/) free tier
  - Também configuramos o domínio no Mailjet e Locaweb para personalizar os remetentes dos e-mails.

### Configurando e rodando o projeto com devcontainer
#### Preparação e ferramentas necessárias
- [Instalar Docker](https://docs.docker.com/engine/install/)
- [Instale o Vs Code](https://code.visualstudio.com/download)
- Para ambos siga os passos de seu SO
#### Utilizando o devcontainer
- Após clonar o projeto e abri-lo com o Vs Code, você deverá receber um prompt para abrir no [devcontainer](https://containers.dev/).
- Após abrir pelo devcontainer, clicando em "Reopen in Container", aguarde o build e o carregamento
- Para rodar o servidor, use o comando: `bin/dev` no terminal.
- A aplicação estará acessível pelo endereço: `http://localhost:3000`
   - O devcontainer também irá configurar o banco de dados com um curso e um usuário de Admin

### Rodando localmente apenas com o banco de dados no container
- Você precisará do ruby instalado via algum gerenciador ou localmente
  - Estou utilizando o [mise](https://mise.jdx.dev/), um gerenciador de versões e linguagens estilo 'asdf'.
- Também precisará do [Docker](https://docs.docker.com/engine/install/)
- Suba o container do banco de dados com o comando `docker compose up` no terminal
- Após subir o container, rode o comando `bundle install` para instalar as dependências do projeto
- Para configurar o banco de dados rode o comando `rails db:setup`
  - Assim, serão criadas as tabelas e o seed com um curso e um usuário de Admin
- Em outro terminal rode o comando `bin/dev` para subir o servidor
- A aplicação estará acessível pelo endereço: `http://localhost:3000`

