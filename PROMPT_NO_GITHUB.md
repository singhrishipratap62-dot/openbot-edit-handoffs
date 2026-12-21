# Paste this to the agent when it has NO GitHub access

Put `OPENBOT_EDIT_HANDOFF_GUIDE.md` in the project folder first, then paste:

---

Read `OPENBOT_EDIT_HANDOFF_GUIDE.md` in this folder in full before doing anything else. You have no GitHub access, so OpenBot will do the GitHub part.

Whatever editing system we build or have built in this session, package it as an OpenBot handoff by following that guide, with these changes to §11:
- Prefer the tools in §1.1. For anything from §1.3, replace it using §2, or list it under Deviations with a side-by-side comparison.
- Build the full handoff layout from §4 in a new folder `openbot-edit-<slug>/` next to this project: every asset (fonts, palette, images, logos, SFX with index, music, LUTs, templates, prompts, reference frames, approved reels), FEEDBACK_LOG.md (my feedback verbatim), RULES.md, STYLE.md, TWEAKS.md, HANDOFF.md, manifest.json, setup.sh, verify.sh, run.sh and a small fixture with a saved words.json and expected outputs.
- Skip creating a repo, Git LFS and pushing. Instead:
  1. Run the §11 secret scan on the folder and remove anything it finds (API keys, tokens, .env values, OAuth files, .claude/settings.local.json).
  2. Write MANIFEST.sha256 for every file.
  3. Zip it as `openbot-edit-<slug>_v1.0.zip`. If the zip is over 4 GB, split it into `part1`, `part2`... under 4 GB each.
  4. Tell me the zip path(s) and size so I can upload them to Google Drive under `OpenBot Handoffs/<slug>/`.
- Do not post or schedule anything, and do not message anyone except me.
- When you finish, give me the one-line takeover message from §11.6 (say "zip on Drive" instead of a repo URL) and the honest §13 checklist.
