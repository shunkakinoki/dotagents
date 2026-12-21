# Skills Management

External global skills are declared in `dotagents/SKILLS.txt` (canonical; `<10` skills = repo only, `10+` = `repo skill1,skill2`) and locked in `dotagents/skills-lock.json`.
- Add/remove: edit `SKILLS.txt`, run `bunx skills add|remove ... --global --yes`, then `cd dotagents && make skills-lock && make skills-install` and commit both files.
- Update/restore: `cd dotagents && make skills-update` (refresh lock) or `make skills-install` (idempotent; `make skills-refresh` reinstalls all).
