# Repository-level

- CI/CD: GitHub Actions + Northflank Pipelines

# Container-level (container as in C4 model)

**Common**

- Authentication: Lucia-auth
  - Session ID stored in a Cookie
- Data validation: Zod
- FE/BE communication: SvelteKit-specific
  - `load` functions for getting data
  - Form actions for mutating data
- Unit testing: Vitest
- E2E testing: Playwright
- Deployment: Northflank Deployment services
- Process management: Docker + Northflank Deployment services
- Docker registry: None (its possible to access images built by Northflank Build services)

**Backend**

- Database: PostgreSQL
  - Local development: Official Docker image
  - Deployment: Northflank PostgreSQL addon
- Database communication: Prisma
- API testing: Playwright API testing

**Frontend**

- Styling: PostCSS + Tailwind CSS
- Component library: Skeleton
- Icon libraries: Unplugin Icons
- Fonts: custom Google Fonts
- Form management: SuperForms
- Component testing: Vitest + Svelte Testing Library

**Networking**

- Domain hosting: Hover.com