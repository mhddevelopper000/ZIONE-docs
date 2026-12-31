# Developer workflows and code portability

[Back to overview](../README.md)

ZIONE aims to support a complete development lifecycle, not only prompt-to-image prototypes.

## Development workspace

- Work on project files in a browser-based editor.
- Inspect live application previews and iterate with the AI assistant.
- Edit the underlying implementation directly.
- Use design references and reusable design-system components.

## Data

ZDB is ZIONE's PostgreSQL database offering. Projects that need persistent data can integrate database resources according to current product availability and permissions. Application developers remain responsible for appropriate schema design, access controls and secure handling of personal data.

## Publishing and portability

ZIONE presents multiple publishing and export routes: hosted project publication, custom domains, GitHub/GitLab workflows, ZIP export, and deployment integrations with Vercel and Netlify. This is important for creators who want to retain the ability to maintain a project elsewhere.

## Integrations and public API

See the [ZIONE API page](https://zione.app/api) for the available API interface and current authentication instructions. Never share private API keys in a repository or issue. Confirm allowed usage and credit costs before making requests.

## Practical validation

Before publishing an application, test core user journeys, inspect failed requests, check mobile layout and accessibility, validate data permissions, and review the generated source. Use a version-control workflow that supports recovery or rollback. These are recommended development practices, not claims that any specific generated application has passed such tests.
