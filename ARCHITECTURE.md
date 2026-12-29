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
```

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
