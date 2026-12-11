# NoctNode documentation

Run `mint instructions` before working on the Mintlify site. If the CLI is unavailable, use `npx mint@latest instructions`.

- Treat `docs.json` as the source of navigation. Put Chinese pages at the root and English pages under `en/` with matching paths.
- Use Mintlify's components for cards, steps, tabs, and callouts. Link to the corresponding locale with root-relative paths.
- Use Console labels when describing a workflow. Verify availability, permissions, and API behavior against the current product.
- Document public workflows and administrator controls. Keep internal infrastructure, credentials, and private endpoints out of the public site.
- Update both languages when changing a feature. Run `mint validate` and `mint broken-links` before publishing.
