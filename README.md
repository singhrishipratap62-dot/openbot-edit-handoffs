# OpenBot Edit Handoffs (hub)

This private repo is the hub for every video-editing system that gets handed to **OpenBot Main**.

- **[OPENBOT_EDIT_HANDOFF_GUIDE.md](OPENBOT_EDIT_HANDOFF_GUIDE.md)**: give this to any AI agent building an edit system with Rishi. It explains what OpenBot's server can run, how to replace tools it can't, and exactly how to package and push the handoff.
- **[PROMPT.md](PROMPT.md)**: a ready-to-paste prompt for the building agent.
- **[PROMPT_NO_GITHUB.md](PROMPT_NO_GITHUB.md)**: the same, for an agent with no GitHub access. It zips the handoff, Rishi puts it on Drive under "OpenBot Handoffs/<slug>/", and OpenBot pushes it to GitHub.
- **[REGISTRY.md](REGISTRY.md)**: one row per handoff repo (`openbot-edit-<slug>`).

Each editing system lives in its **own private repo** named `openbot-edit-<slug>`. This hub only holds the guide and the registry.
