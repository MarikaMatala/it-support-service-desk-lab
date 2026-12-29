# Architecture overview

IT Support & Service Desk Learning Lab is a documentation-first learning repository. It organises simulated support exercises, reflections, resources and reusable templates; it is not a deployed service-desk application.

```mermaid
flowchart TD
  Learner["Learner / reviewer"] --> Readme["README.md<br/>project entry point"]
  Readme --> Exercises["documentation/exercises/"]
  Readme --> Reflections["documentation/reflections/"]
  Readme --> Resources["documentation/resources/"]
  Exercises --> Template["templates/exercise-template.md"]
  Template --> ExerciseRecord["Structured exercise write-up"]
  Assets["assets/screenshots/"] --> ExerciseRecord
  Docs["Learning goals and progress notes"] --> Readme
  Repo["Markdown repository"] --> Actions["GitHub Actions"]
  Actions --> LinkCheck["Internal Markdown link checks"]
  click Readme "https://github.com/MarikaMatala/it-support-service-desk-lab/blob/main/README.md" "Open README.md" _blank
  click Exercises "https://github.com/MarikaMatala/it-support-service-desk-lab/tree/main/documentation/exercises/" "Open documentation/exercises/" _blank
  click Reflections "https://github.com/MarikaMatala/it-support-service-desk-lab/tree/main/documentation/reflections/" "Open documentation/reflections/" _blank
  click Resources "https://github.com/MarikaMatala/it-support-service-desk-lab/tree/main/documentation/resources/" "Open documentation/resources/" _blank
  click Template "https://github.com/MarikaMatala/it-support-service-desk-lab/blob/main/templates/exercise-template.md" "Open templates/exercise-template.md" _blank
  click ExerciseRecord "https://github.com/MarikaMatala/it-support-service-desk-lab/blob/main/documentation/exercises/helpdesk/01-legal-name-change-account-update.md" "Open documentation/exercises/helpdesk/01-legal-name-change-account-update.md" _blank
  click Assets "https://github.com/MarikaMatala/it-support-service-desk-lab/tree/main/assets/" "Open assets/" _blank
  click Docs "https://github.com/MarikaMatala/it-support-service-desk-lab/blob/main/documentation/learning-goals.md" "Open documentation/learning-goals.md" _blank
  click Repo "https://github.com/MarikaMatala/it-support-service-desk-lab/blob/main/README.md" "Open README.md" _blank
  click Actions "https://github.com/MarikaMatala/it-support-service-desk-lab/tree/main/.github/workflows/" "Open .github/workflows/" _blank
  click LinkCheck "https://github.com/MarikaMatala/it-support-service-desk-lab/blob/main/.github/workflows/documentation-checks.yml" "Open .github/workflows/documentation-checks.yml" _blank
```

## Interactive diagram

Select a diagram node to open its corresponding source file, folder or project page in GitHub. Links open in a new tab.

## Component map

| Area | Responsibility |
|---|---|
| `documentation/exercises/` | Simulated support scenarios grouped by topic |
| `documentation/reflections/` | Learning reflections and takeaways |
| `documentation/resources/` | Supporting reference material |
| `templates/exercise-template.md` | Consistent structure for exercise records |
| `assets/screenshots/` | Reviewed visual evidence, where included |
| `documentation/learning-goals.md` and `progress.md` | Learning scope and recorded progress |
| `.github/workflows/` | Documentation quality automation |

## Documentation flow

1. Start from the README and select a learning scenario.
2. Record the request, investigation, simulated actions, verification and lessons using the exercise template.
3. Add supporting screenshots only after checking that they expose no credentials or personal information.
4. GitHub Actions checks internal Markdown links.

The exercises describe learning and simulated environments, not professional IT administration or service-desk employment.

## Verification note

The repository currently has no application runtime or backend. The diagram maps its learning-documentation workflow.
