# Design

## Documents

| Document | Link |
| --- | --- |
| Project scope | [docs/project-scope.md](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/project-scope.md) |
| System architecture — planned (v0.1) **and implemented** (Milestone 2 update) | [docs/system-architecture.md](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/system-architecture.md) · [implemented section](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/system-architecture.md#update-for-milestone-2-implemented-architecture) |
| UML diagrams index and notation notes | [docs/diagrams/README.md](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/README.md) |
| Wireframes (home/search, details, add craft, map) | [docs/wireframes.md](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/wireframes.md) |
| Technology evaluation (Django vs. Spring Boot, React, PostgreSQL) | [docs/technology-evaluation.md](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/technology-evaluation.md) |
| Design changes and reasoning | [milestone-review.md §4](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/milestone-review.md#4-design-changes-and-reasoning) |

## Architecture (implemented)

```text
Browser (React + TypeScript + Leaflet)
        |  HTTPS, same origin
gunicorn -> Django + Django REST Framework   (WhiteNoise serves the built React app)
        |
PostgreSQL (Render): data and uploaded photos
```

- One Docker image: the React app is built in a build stage and served by Django, so API and frontend share one origin ([Dockerfile](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/Dockerfile)).
- Token authentication (DRF); the token is revoked on logout.
- Photos are stored in PostgreSQL through a custom storage backend ([DatabaseStorage](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/storage.py#L16)) because the free hosting tier has no persistent disk ([#23](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/pull/23)).
- PostgreSQL in deployment (`DATABASE_URL`), SQLite for local development ([DATABASES](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/config/settings.py#L94)).

## UML diagrams (as implemented)

Sources are Mermaid files; PNG and SVG are exports. They describe the code on `main`.

### Class diagram
Entities, attributes, multiplicities and delete rules — code: [crafts/models.py](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/models.py)

![Class diagram](https://raw.githubusercontent.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/main/docs/diagrams/class-diagram.png)

[PNG](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/class-diagram.png) · [SVG](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/class-diagram.svg) · [source](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/class-diagram.mmd)

### Sequence diagram: add a craft
The demo workflow: suggest a category, moderator approval, publish a craft with tags, parts and a photo, with the 401 / 400 / 201 outcomes — code: [crafts/views.py](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/views.py), [crafts/serializers.py](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/serializers.py), [frontend/src/App.tsx](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/frontend/src/App.tsx)

![Sequence diagram](https://raw.githubusercontent.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/main/docs/diagrams/sequence-add-craft.png)

[PNG](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/sequence-add-craft.png) · [SVG](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/sequence-add-craft.svg) · [source](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/sequence-add-craft.mmd)

### State diagram: category
Life cycle of a category under moderation — code: `Category.approved`, [CategorySuggestionView](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/views.py#L131), [CategoryAdmin](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/admin.py#L18)

![State diagram](https://raw.githubusercontent.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/main/docs/diagrams/state-category.png)

[PNG](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/state-category.png) · [SVG](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/state-category.svg) · [source](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/main/docs/diagrams/state-category.mmd)

## Data model

`User 1—* Craft *—1 Category`, `Craft *—* Tag`, `Craft 1—* CraftPart`, `StoredFile` (photo bytes).

| Model | Code | Notes |
| --- | --- | --- |
| Category | [Category](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/models.py#L6) | `approved` flag; craft → category is `PROTECT` |
| Tag | [Tag](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/models.py#L14) | reusable, many-to-many |
| Craft | [Craft](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/models.py#L21) | owner `SET_NULL`, optional weight/volume, latitude/longitude |
| CraftPart | [CraftPart](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/models.py#L47) | `CASCADE` with its craft, ordered by `position` |
| StoredFile | [StoredFile](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/blob/v0.9/crafts/models.py#L64) | photo content stored in the database |
| Migrations | [crafts/migrations/](https://github.com/AnilBASARAN/SWE573-SoftwareDevelopmentAssignment/tree/v0.9/crafts/migrations) | 0001 … 0010 |
