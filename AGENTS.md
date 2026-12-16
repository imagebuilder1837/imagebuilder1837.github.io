# Repository guidance

- This branch contains the Hexo source. The published site currently comes from `main`; do not change Pages settings or run deployment without explicit approval.
- `themes/clover-evo` is a separate Git submodule. Commit theme changes in its repository, then update and commit the blog's submodule pointer.
- Add tests, broaden checks, or introduce testing infrastructure only with explicit user approval. Existing checks may be adapted to approved changes within their current scope, but explicitly notify the user of the changes and reasons.

## Documentation

Read and maintain relevant documentation as its knowledge is used or changed. Create files when actual knowledge exists:

- `README.md`: modify only when explicitly requested by the user.
- `docs/writing.md`: read before writing or editing Chinese blog posts or project documentation, or adding math to posts.
- `docs/user/`: extended user documentation beyond `README.md`.
- `docs/product.md`: product positioning, mental model, design principles, and explicit non-goals.
- `docs/architecture.md`: overall architecture, module responsibilities, code entry points, and key runtime flows.
- `docs/development.md`: environment setup, build, and debug guide. Keep dependency pins in the manifests and lockfile.
- `docs/external/`: reusable investigated facts about external systems.

## Work Records

Change-specific decision records and multi-session execution progress live on the project's issue tracker. Keep lasting architectural trade-offs in `docs/adr/`. Modify the tracker only when explicitly requested by the user or within an authorized skill workflow.

## Agent skills

### Issue tracker

Use GitHub Issues in `imagebuilder1837/imagebuilder1837.github.io`, including for tasks that change the theme. See `docs/agents/issue-tracker.md`.

### Domain docs

Before changing domain language or recording a design decision, read `docs/agents/domain.md`.
