<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting published git history — force pushing, or rebasing/amending/squashing commits that are already pushed — as it rewrites history on Lovable's side and the user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Keep TanStack Start's Vite-backed file routes because the project template depends on them; implement the requested React/Vite/Tailwind experience without adding a UI library.
- Keep all website content in a shared client-side mock store, persisted in localStorage, because the requested admin is a demo without a backend or database.
- Treat the admin login as a visual demonstration only, never as real authorization, because its credentials and storage are visible to every browser user.
