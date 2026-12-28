# CreatorHub Studio

CreatorHub is a browser-based creator workspace for organising deliverables across a simple three-stage workflow.

## Run locally

This is a static front-end project. From the repository directory, start a local server:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

## Workspace

- Organise work across **Ideas**, **In Progress**, and **Ready** lanes.
- Create tasks from the workspace form.
- Review scheduled work in the calendar and upcoming-items panel.
- Switch between dark and light appearance.
- Use the responsive layout on desktop and smaller screens.

## Project boundaries

CreatorHub is a front-end workspace concept. The repository does not document a connected team service, authentication provider, or remote collaboration backend. Treat displayed people, tasks, and dates as demo workspace content unless the running application explicitly establishes otherwise.

## Before extending the project

1. Verify task creation, movement between lanes, and date handling in a browser.
2. Confirm whether task changes persist after refresh and document the actual storage boundary.
3. Test the layout at mobile and desktop widths.
4. Keep demo data clearly distinguishable from real client or creator records.
