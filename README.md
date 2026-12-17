# DevShowcase

[Open the portfolio builder](https://devshowcase-fullstack.vercel.app/) · [Spring Boot backend](backend/) · [React frontend](devshowcase-frontend/)

DevShowcase lets developers maintain one project collection and share it as a public portfolio or a PDF. Each entry brings together a description, technology stack, source repository and live demo.

## Try the workflow

1. Register or sign in and create a project in the dashboard.
2. Edit the project and open the public portfolio in a separate browser window.
3. Check the links, download the PDF and return to the dashboard to review views.

The API runs on Render and may take time to start. The public portfolio URL includes the account email address, so use an address you are comfortable sharing.

## Architecture

- **React and Bootstrap** render the dashboard and public portfolio. The [Axios client](devshowcase-frontend/src/services/api.js) attaches a bearer token to outgoing requests when one is available.
- **Java 21, Spring Boot and Spring Security** handle the REST API and JWT authentication. Signed-in users manage their projects and update their profile or password.
- **Spring Data JPA and Hibernate** persist records in PostgreSQL. The [application configuration](backend/src/main/resources/application.properties) reads connection settings from the environment.

## API examples

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/users` | Register |
| POST | `/api/users/login` | Sign in |
| GET | `/api/projects/my` | List the signed-in user's projects |
| PUT | `/api/projects/{id}` | Edit a project |
| DELETE | `/api/projects/{id}` | Delete a project |
| GET | `/api/projects/portfolio/{email}` | Read a public portfolio |

## Run locally

Install JDK 21, Node.js with npm and PostgreSQL. Create a dedicated development database named `devshowcase`. Hibernate is configured to update the schema at startup.

```sh
git clone https://github.com/ShubankarSai/devshowcase-fullstack.git
cd devshowcase-fullstack/backend
export DATABASE_URL='jdbc:postgresql://localhost:5432/devshowcase'
export DATABASE_USERNAME='your_local_user'
export DATABASE_PASSWORD='your_local_password'
sh mvnw spring-boot:run
```

Replace the placeholders locally. Keep credentials out of Git. The API defaults to port 8080 unless `PORT` is set.

In [config.js](devshowcase-frontend/src/config.js), temporarily set `BASE_URL` to `http://localhost:8080` for local testing. The checked-in value points to Render. Leave off `/api` because the Axios client adds it.

From the repository root in another terminal, run

```sh
cd devshowcase-frontend
npm install
npm start
```

Open [the local frontend](http://localhost:3000). Confirm that requests go to the local API before creating test data.

## Future enhancements

- Email authentication and verification for real users  
- Password reset via email  
- Profile image upload  
- GitHub API integration (auto-fetch repositories)  
- Project screenshots/media support  
- Dark mode  
- Deployment with CI/CD pipeline  
- Custom domain support  
- Analytics for portfolio views (charts, insights)  
- Role-based access (admin/user)   

---

[Shubankar Sai K](https://github.com/ShubankarSai) · [LinkedIn](https://www.linkedin.com/in/shubankarsaik/)
