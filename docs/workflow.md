# Application creation workflow

[Back to overview](../README.md)

A typical workflow in ZIONE is intended to take a creator from an initial idea to an inspectable, publishable project.

```mermaid
flowchart LR
  A[Describe the project] --> B[Plan and define requirements]
  B --> C[Generate or edit code]
  C --> D[Live preview and inspect]
  D --> E{Changes needed?}
  E -- Yes --> C
  E -- No --> F[Configure database and integrations if needed]
  F --> G[Test and review]
  G --> H[Publish or export]
```

1. **Describe:** define the audience, scope, desired interaction and design.
2. **Plan:** clarify features and acceptance criteria before implementation.
3. **Build:** generate or edit project files through the AI development workflow.
4. **Preview:** inspect the result, test interactions and refine visual details.
5. **Data & integrations:** configure database resources and required services, subject to the current plan and permissions.
6. **Review:** check responsive layouts, error states, accessibility, security and functional requirements. AI-generated code should not be assumed correct.
7. **Publish or export:** use an available deployment path or export the code for further development.

This diagram is a conceptual explanation of the product workflow. It is not a disclosure of ZIONE's proprietary architecture or a guarantee that each generated project passes every validation automatically.
