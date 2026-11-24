# Draft HTML

Each app's ideal pages as static HTML: what a page contains and how it is built from the runtime's components. Pages live in `apps/<CanApp>/html/`. [shell.html](shell.html) is the shared frame every page copies.

When sources disagree, `.can` and `.md` win over the HTML, and the HTML wins over the PNGs in `playwright/references/`. The PNGs show the intended look and feel; the HTML shows the content, controls and structure.

Rules:

- Use only classes that `packages/ui/dist/browser/can-style.css` defines: daisyUI components, the `can-*` hooks and the short utility list in `packages/ui/src/browser/style.css`. The runtime has no Tailwind compiler, so any other class does nothing. A page that needs a missing class is a finding, not a reason to add inline styles.
- Follow the markup the runtime emits (`packages/ui/src/`) unless the page shows a deliberate improvement, marked with an `<!-- ideal: ... -->` comment.
- Keep every `.can` element, label and action. Mark each block with a comment naming its `.can` line.
- Show every state the requirements name. The main file shows the populated page; `<page>-states.html` shows empty, loading, failed, validation, conflict and pending states.
- Sample data follows the app's fixtures. Use English captions; Dutch variants stay in the `.can` source.

Open a page directly in a browser from a canlang checkout with `packages/ui` built (`bun run build --filter=@canlang/ui`), since the stylesheet link is a relative path to its build output.
