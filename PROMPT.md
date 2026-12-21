# Paste this to the agent that builds the edit system

Read `OPENBOT_EDIT_HANDOFF_GUIDE.md` from the private repo `singhrishipratap62-dot/openbot-edit-handoffs` in full before doing anything else.

Whatever editing system we build or have built in this session, package it as an OpenBot handoff by following that guide exactly:
- Prefer the tools in §1.1 from the start. For anything from §1.3, replace it using §2, or list it under Deviations with a side-by-side comparison.
- Put every asset (fonts, palette, images, logos, SFX with index, music, LUTs, templates, prompts, reference frames, approved reels) inside the repo, or on Drive under "OpenBot Handoffs/<slug>/" if it's over 1.5 GB.
- Write my feedback verbatim into FEEDBACK_LOG.md, distil it into RULES.md, and fill STYLE.md and TWEAKS.md.
- Include a small fixture with a saved words.json and expected outputs, plus setup.sh, verify.sh and run.sh.
- Create a PRIVATE repo `singhrishipratap62-dot/openbot-edit-<slug>`, confirm it is private before the first push, use Git LFS, run the secret scan, push, tag `v1.0-handoff`, and add a row to REGISTRY.md in the hub repo.
- Do not post or schedule anything, and do not message anyone except me.
- When you finish, give me the one-line takeover message from §11.6 and the honest §13 checklist.
