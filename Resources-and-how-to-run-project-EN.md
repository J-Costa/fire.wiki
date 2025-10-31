[For Wiki in (pt-BR)](https://github.com/J-Costa/fire/wiki/Recursos-e-como-rodar-o-projeto-pt%E2%80%90BR)

---

### Stack and resources:
- Ruby: 3.4.3
- Rails: 8.0.2
- Authentication: [Devise](https://github.com/heartcombo/devise) gem
- Javascript: Was [~Alpine.js~](https://alpinejs.dev/), but updated to [Stimulus](https://stimulus.hotwired.dev/)
- CSS: [Tailwind CSS v3](https://v3.tailwindcss.com/docs/installation)
- HTML Components: [HyperUi](https://www.hyperui.dev/)
- Database: PostgreSQL 16.9 via container and devcontainers, in Prod, on Heroku, 16.6 via add-on essential-0
- Hosting: Heroku basic Dynos and PostgreSQL add-on, via [Github Student](https://education.github.com/pack?sort=newest&tag=Cloud) bonus
- Domain: [Locaweb](https://www.locaweb.com.br/registro-de-dominio-web/), URL `kryptontreinamentos.com.br` acquired for 1 year.
- Cloud: [AWS S3](https://aws.amazon.com/pt/s3/?did=ft_card&trk=ft_card) to store blobs from active storage in Prod.
- E-mail service: [Mailjet](https://www.mailjet.com/pricing/) free tier
  - with domain configured on Mailjet and Locaweb to customize e-mail sender.

### Running project with devcontainer
#### Preparation and needed steps
- [Install Docker](https://docs.docker.com/engine/install/)
- [Install Vs Code](https://code.visualstudio.com/download)
- For both follow steps for your SO
#### Using devcontainer
- After cloning the project and opening it with Vs Code, you should be prompted to open with [devcontainer](https://containers.dev/).
- After opening with devcontainer, clicking on "Reopen in Container", wait for the build and load
- To run, use the commando `bin/dev` on your terminal
- You can access the app on: `http://localhost:3000`
   - The devcontainer also runs automatically the `rails db:setup` which configures the database and creates an Admin user.

### Running locally only with the database on container
- You will need ruby to be installed locally or via some version manager like asdf or rbenv.
  - I'm using [mise](https://mise.jdx.dev/)
- [Docker](https://docs.docker.com/engine/install/) also is needed 
- Run the container with the database via `docker compose up` on terminal
- Then run `bundle install` to install the dependencies of the project
- To configure the database run `rails db:setup`
  - The databases will be created and a seed with a course and an Admin user.
- On another terminal run `bin/dev` to start the server
- The app will be accessible on `http://localhost:3000`
