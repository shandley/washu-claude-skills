# washu-claude-skills

Claude Code skills for researchers using WashU computing. The main audience is WashU
staff and students who work on the HTCF and RIS Compute2 clusters, plus a couple of
general-purpose skills for scientific work that are useful to anyone.

A **skill** is a directory containing a `SKILL.md` (with YAML frontmatter) and any
companion files. Claude Code auto-discovers a skill when your request matches its
`description`, and you can also invoke it by name (for example `/hpc`).

## Available skills

| Skill | What it does |
|---|---|
| [`hpc`](hpc/) | Primes a session with the WashU HPC environment (HTCF and RIS Compute2): connection, filesystems and quotas, conda/LMOD software, SLURM partitions and sbatch headers, containers, job monitoring, and the failure modes specific to each cluster. Personalize the placeholders before first use. |
| [`restart`](restart/) | Prepares a session for a reboot: updates project memories, records running HPC jobs, checks git status, flags anything time-sensitive, and prints a restart checklist. |
| [`verify-references`](verify-references/) | Verifies scientific identifiers (UniProt, Pfam, InterPro, GO, ChEBI, NCBI accessions, DOI, PMID, ORCID, arXiv) against authoritative sources to catch hallucinated IDs. Ships a stdlib-only `verifier.py`. |
| [`figure-review`](figure-review/) | Reviews a scientific figure for accuracy (claims match the data), aesthetics (Wilke/Tufte), and interpretability (the main message is visually dominant). |

`hpc` and `restart` assume a WashU cluster setup and use placeholders you fill in.
`verify-references` and `figure-review` have no WashU or institution-specific content
and work anywhere.

## Installing a skill

Claude Code loads skills from `~/.claude/skills/`. Clone this repo, then symlink or copy
the skill directories you want:

```bash
git clone https://github.com/shandley/washu-claude-skills.git
cd washu-claude-skills

# symlink (stays updated on git pull)
ln -s "$PWD/verify-references" ~/.claude/skills/verify-references
ln -s "$PWD/figure-review"     ~/.claude/skills/figure-review

# copy (frozen, locally editable -- better for skills you personalize)
cp -R hpc     ~/.claude/skills/hpc
cp -R restart ~/.claude/skills/restart
```

Symlinking keeps a skill current when you `git pull`. Copying gives you a frozen,
editable version, which is the better choice for `hpc` and `restart` because you edit
placeholders into them.

After installing, start a new Claude Code session so it picks up the skill. Verify with
`/hpc`, `/restart`, `/verify-references`, or `/figure-review`.

## Personalizing `hpc` and `restart`

These two capture shared WashU cluster knowledge with personal details replaced by
placeholders. Fill them in for your account before relying on them.

`hpc` placeholders:

- `<washu-key>` your WashU/cluster username (the literal `$USER` works in most shell commands)
- `<lab>` your lab or group storage namespace on HTCF (the directory under `/lts/`, `/ref/`, `/scratch/`)
- `<allocation>` your RIS storage allocation name (often your username or lab)
- `<compute2-account>` your RIS SLURM billing account (often `compute2-<lab>`)
- SSH host aliases (`htcf`, `ris`, `ris-3`) are suggestions. Define them in `~/.ssh/config`.

`restart` placeholders:

- `<cluster>` and `<cluster-2>` your SSH host aliases
- `<user>` your cluster username (or `$USER`). If you do not use a cluster, skip the HPC step.

The cluster facts in `hpc` (hostnames, filesystem layout, partitions, hardware, and the
known failure modes) reflect HTCF and RIS Compute2 as of mid-2026. Clusters change, so
verify anything critical against the current [HTCF docs](https://htcf.github.io/docs/)
and [RIS docs](https://docs.ris.wustl.edu/) before depending on it.

## Contributing

1. Create a directory named after the skill, containing `SKILL.md` with frontmatter
   (`name`, `description`, `version`, `user-invocable`, `argument-hint`).
2. Keep it clean: no usernames, emails, SSH keys, secrets, machine-specific paths, or
   project-specific details. Use placeholders for anything personal, and add a
   "Personalize before first use" note at the top if the skill needs it.
3. Add a row to the table above.
4. Open a pull request.

## License

MIT. See [LICENSE](LICENSE).
