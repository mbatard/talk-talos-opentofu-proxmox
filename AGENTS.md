# Repository notes

- This repo has two parts: Slidev presentation in `slides/` and staged OpenTofu demo stacks in `opentofu/talos/`; there is no root build/test command.
- Slides source is `slides/slides.md`. Content edits must also be mirrored in `slides/slides-standalone.html` and `slides/slides-standalone-condensed.html`; no generator for these HTML copies is configured.
- Slide commands: `cd slides && npm ci`, then `npm run dev`, `npm run build`, `npm run preview`, or `npm run export` (Node.js >= 22.22). `slides/dist/` is generated output, not the source to edit.
- The demo stacks are applied in order via `opentofu/talos/scripts/01-...sh` through `05-...sh`. These scripts expect the repo content under `$HOME/opentofu/talos` and load `opentofu/talos/.env` as shell code where applicable.
- Stack `04-add-talos-worker-node` reads `../01-proxmox-talos/terraform.tfstate` for cluster secrets/configuration; retain stack ordering and state paths when changing it.
- Demo scripts run real infrastructure operations, including `tofu apply -auto-approve` and `tofu destroy`; do not execute them without explicit authorization and the user's Proxmox/Kubernetes environment.
- Upgrade scripts use `opentofu/talos/05-upgrade-talos-and-k8s/upgrade.env`; Talos/Kubernetes upgrades are performed with `talosctl`, not OpenTofu. See that directory's README.
- No repository CI, lint, or test configuration is present; for Terraform changes, use `tofu fmt -check` and `tofu validate` in the affected stack when OpenTofu and its provider initialization are available.
