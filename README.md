# align. 🎉

**A platform that connects event organizers with the right service providers.**
Organizers describe their event, browse approved providers and send them targeted requests. An AI service scores each provider for the event and explains why it was recommended.

🔗 **Live demo:** [eventsalign.vercel.app](https://eventsalign.vercel.app/) (interface in French)

![align. – home page](docs/home.png)

## Features

- **Three roles:** organizer, service provider and admin, each with its own permissions
- **Event brief:** type, date, number of guests and budget
- **Approved providers only:** the admin validates provider profiles before they appear
- **Targeted requests:** organizers send requests to providers, who accept or decline them
- **Explained recommendations:** a FastAPI service scores providers for each event and explains every recommendation

![align. – recommendations](docs/recommendations.png)

## Architecture

| Folder | Role | Stack |
|---|---|---|
| `back/` | REST API, authentication, business logic | Java, Spring Boot, JWT, PostgreSQL |
| `front/` | Web interface for the three roles | Angular, TypeScript |
| `ai/` | Provider scoring and explanations | Python, FastAPI |

Front end, back end and database are deployed.

## Run it locally

See [LOCAL_SETUP.md](LOCAL_SETUP.md).

## Tech stack

Java · Spring Boot · Spring Security (JWT) · PostgreSQL · Angular · TypeScript · Python · FastAPI · Vercel
