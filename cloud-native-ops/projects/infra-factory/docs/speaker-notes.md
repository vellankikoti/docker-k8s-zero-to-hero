# 🎤 Infra Factory: speaker notes for the teacher

> For anyone teaching the [Infra Factory README](../README.md) live, in a classroom, a workshop or a screen-share.
> **Goal of the session:** every attendee types real `terraform` commands, sees real things appear in a cluster, and leaves able to *explain* Terraform to someone else.
> You do not need to be a Terraform expert. Read **Section 1** (5 minutes), skim the stage you are about to teach, and keep **Section 5** (the question bank) open.

---

## 1. The one-page glimpse

**What it is.** A hands-on Terraform course in 10 stages. Learners **write the `.tf` files themselves** and type the real commands. The "world" is a Kubernetes cluster, so it costs nothing and every result is visible with `kubectl`. The running example is an **IPL league**: three environments (dev, staging, prod) for the *IPL Match Day* app (RCB vs CSK, live in the browser).

**The five words that carry the whole course** (draw these on the board once, point back to them all day):

| Word | Cricket-league picture | One-line truth |
|---|---|---|
| **Infrastructure as Code** | one written blueprint for every stadium | the environment is a file in Git, not a memory |
| **`plan`** | the architect shows the drawing *before* a brick is laid | read it, then decide |
| **`apply`** | build exactly the drawing you approved | asks `yes` first |
| **State** | the architect's notebook of what is built | lose it and he builds a second stadium |
| **Drift** | a groundsman quietly widens the boundary rope | reality no longer matches the blueprint |
| *(bonus)* **Policy** | a building inspector reads the drawing first | a robot says "no" before anything is built |

**The journey in one line:** *write one resource → add variables → build a landing zone and catch a hand-edit → move state into the cluster and watch the lock → make it a module and three environments → adopt something built by hand → ship the app with Helm → add a policy gate → see a pipeline → destroy and prove it.*

**What attendees will say at the end:** "I can read a plan and spot a `forces replacement`. I know where state lives and why it is locked. I can refactor with `moved`, adopt with `import`, deploy with Helm, and gate with policy."

### Timing (one 3-hour workshop, or split into two sessions)

| Block | Stages | Minutes (README) | Teach pace |
|---|---|---|---|
| **Session A: the core loop** | Setup, 1, 2, 3 | 5 + 20 + 15 + 25 | ~80 min |
| *break* | | | 10 min |
| **Session B: teams and state** | 4, 5, 6 | 20 + 30 + 15 | ~80 min |
| **Session C: ship it safely** | 7, 8, (9), 10 | 30 + 25 + (30) + 10 | ~80 min |

Stage 9 (the Jenkins pipeline) needs about 3 GB free and is **optional**: for a small lab, *describe* it using the table in the README and skip the run.
If you only have **90 minutes**: Setup, 1, 3, 5, 10. That is the "aha" path (plan, drift, modules).

---

## 2. Before the session (15 minutes, the day before)

**You need:** a cluster (kind on a laptop is best, [guide](../../../../cicd-observability/local-cluster/README.md)), `kubectl`, internet (Terraform downloads providers from the registry).

Run this yourself once, exactly as the learners will:
```bash
git clone https://github.com/vellankikoti/docker-k8s-zero-to-hero.git
cd docker-k8s-zero-to-hero
git pull
kubectl get nodes
./cloud-native-ops/projects/infra-factory/scripts/up.sh --basic
```
For Stages 7 and 8 also run `./cloud-native-ops/projects/infra-factory/scripts/up.sh` (it builds the app image in the cluster, about 1 to 3 minutes, so do this *before* the room fills).

**Checklist**
- [ ] `terraform version` works in a **new** terminal (if not: `export PATH="$HOME/.local/bin:$PATH"`).
- [ ] You have done Stage 1 end to end once. Then reset: `./cloud-native-ops/projects/infra-factory/scripts/cleanup.sh -y`.
- [ ] Docker is available if you will run Stage 8 (the policy checker runs in a container).
- [ ] Two terminals visible on your screen: one for typing, one running `kubectl get ns -w` (the "scoreboard" that makes changes feel live).
- [ ] Font size big enough for the back row.
- [ ] A **fallback**: the finished files for every stage are in [`solutions/stage-N/`](../solutions/). Anyone who falls behind can copy them and keep up.

**Three rules to tell the room at the start**
1. "`terraform apply` will ask you a question. **Type the full word `yes`.** `y` or Enter means no, and nothing is built."
2. "Predict before you press Enter. Wrong guesses are the best part."
3. "Stuck? `check.sh N` tells you exactly what is missing. It never judges, it only points."

---

## 3. The opening (5 minutes): make them want it

**Hook (say it, don't read it):**
> "It is the IPL final. A million fans open the app. Your boss says: *'We need three copies of this: practice, rehearsal and the real one. Same setup, three sizes. And tomorrow someone will change something by hand and nobody will remember who.'*
> You have two choices. Phone the groundsman and *explain* what you want, three times. Or hand over **one blueprint** and say *'build this.'*
> Today you become the person who writes the blueprint."

**Show the destination** (2 minutes, optional but powerful): open the finished app. If you have a cluster up already: `kubectl -n iac-dev port-forward --address 0.0.0.0 svc/match-day 8083:80` and show the live RCB vs CSK page. *"By the end of the day you will have built this, from files you wrote, and you will be able to change it with one number."*

**Ask the room (hands up):** "Who has built a server or a setup by clicking in a console? Who has been unable to recreate it later?" Almost everyone. That pain is the reason Terraform exists.

---

## 4. Stage by stage

Each stage below has: **Goal**, **Say** (the story in one breath), **Do** (the beats), **Predict** (ask before running), **Wow moment**, **Stumbles**, **Check questions** (answers in italics) and **Bridge**.
Timings are the README's. Teach at roughly the same pace; the typing is the learning.

### Setup (5 min): the toolbox
- **Goal:** everyone has `terraform` and the state store.
- **Say:** "`up.sh --basic` gives you only what a company hands you on day one: the Terraform program and a place for its notebook. Everything else you write."
- **Stumbles:** `terraform: command not found` in a new terminal, so run `export PATH="$HOME/.local/bin:$PATH"` (a README line does this too). `namespaces "tfstate" not found` means they skipped `up.sh --basic`.
- **Bridge:** "Now we write our first line of infrastructure."

### Stage 1: Your first resource (20 min)
- **Goal:** the core loop `init → fmt → validate → plan → apply`, and that applying twice changes nothing.
- **Say:** "A Terraform file *describes* what you want. Terraform compares it with what exists and does only the difference."
- **Do:** (1) learners create `~/ipl-infra/main.tf` (one namespace, `ipl-dev`, with owner and cost labels). (2) `terraform init`: "it downloads the Kubernetes plugin". (3) `fmt`, `validate`: "spell-check and grammar-check". (4) `terraform plan`: **stop and read the drawing together**: `Plan: 1 to add`. (5) `kubectl get ns ipl-dev` says *not found*. (6) `terraform apply`, type `yes`. (7) `kubectl get ns ipl-dev --show-labels`.
- **Predict (hands up):** "I run `terraform plan` again right now. What does it say?" *`No changes.` Terraform is idempotent: the difference is zero, so it does nothing. That is what makes it safe to run again and again.*
- **Wow moment:** the namespace appears in the `kubectl get ns -w` window the instant `apply` finishes.
- **Stumbles:** typed `y` at the prompt (*"Apply cancelled" is Terraform being polite: run it again and type `yes`*). A YAML-style typo → `validate` catches it, which is a teaching moment for why `validate` exists.
- **Check questions:**
  1. What is the difference between `plan` and `apply`? *`plan` only shows; `apply` changes things.*
  2. What is `terraform.tfstate`? *Terraform's notebook of what it built.*
  3. Which file should you commit to Git, `.terraform/` or `.terraform.lock.hcl`? *The lock file (it pins plugin versions). Never `.terraform/`.*
- **Bridge:** "One hard-coded name works for dev. What about staging and prod?"

### Stage 2: Variables, outputs and a plan that warns you (15 min)
- **Goal:** variables, locals, outputs, the usual file layout, and **reading a destructive plan**.
- **Say:** "A variable is an input, a local is a named calculation, an output is a result you can read afterwards."
- **Do:** split into `versions.tf`, `variables.tf`, `main.tf`, `outputs.tf`. Run `terraform plan`: it must say **`No changes`** (a refactor that changes nothing). Then `terraform output`.
- **Predict:** "Someone asks for a different environment: `terraform plan -var env=staging`. Will it just add a second namespace?" *No: `must be replaced`, `forces replacement`, `1 to add, 1 to destroy`. A namespace's name is its identity, so Terraform destroys `ipl-dev` and creates a new one.*
- **Wow moment (the most important one in the course):** the red/amber `-/+ forces replacement` line. Say slowly: *"In a company, this line could be a database. This is why we always read the plan."* **Do not apply it.**
- **Stumbles:** learners who *do* apply. Recovery: copy `solutions/stage-2/` over their folder, `terraform apply`, type `yes`.
- **Check questions:**
  1. What words in a plan should make you stop? *`forces replacement`, `must be replaced`, `destroy`.*
  2. Why is "No changes" after a refactor good news? *It proves the refactor did not change what is built.*
- **Bridge:** "An environment is more than a name. Let's build a proper landing zone."

### Stage 3: The landing zone, and catching a hand-edit (25 min)
- **Goal:** resource **references** create order; `state list/show`; **drift** shows up in `plan` and `apply` repairs it.
- **Say:** "Before any app lands, an environment needs rules: a fair-share limit, sensible defaults, and a locked front door."
- **Do:** add a ResourceQuota, a LimitRange and a default-deny NetworkPolicy (all referring to the namespace). Show the plan: "I never wrote *first this, then that*. Terraform worked out the order from the references." `terraform state list`, `terraform state show kubernetes_resource_quota_v1.budget`.
- **The drift drama** (do this slowly, it is the best moment of the first half):
  1. "A tired colleague 'fixes it quickly'." Run the `kubectl patch` that sets `pods` to 60.
  2. `kubectl -n ipl-dev get resourcequota environment-budget` shows `pods: 0/60`.
  3. **Predict:** "What will `terraform plan` say?" *It notices: `~ "pods" = "60" -> "6"`, `Plan: 0 to add, 1 to change`. The code wins.*
  4. `terraform apply`, type `yes`, and `kubectl` shows `0/6` again.
- **Wow moment:** Terraform *noticed a change nobody told it about*. Ask: "How did it know?" *It compares the real world with its notebook and with your code.*
- **Stumbles:** a slow cluster reports `Quotas don't match after creation`: run `terraform apply` again (the README table covers it).
- **Check questions:**
  1. What is drift? *The real world no longer matches the code.*
  2. How does Terraform decide what to build first? *From references between resources.*
  3. Why do teams stop people editing production by hand? *Hand-edits are invisible, unreviewed and un-repeatable; drift hides them.*
- **Bridge:** "Our notebook is a file on *my laptop*. What if my laptop dies?"

### Stage 4: State in the cluster, and the lock (20 min)
- **Goal:** why state must be shared, safe and **locked**; migrating it; seeing a lock error.
- **Say:** "Laptop lost? The architect forgets everything and builds a second stadium. Two people apply at once? The notebook gets corrupted."
- **Do:** add the `backend "kubernetes"` block. `terraform init -migrate-state`, answer `yes` ("copy my existing state"). `kubectl -n tfstate get secret`. Delete the local copy. `terraform plan` says `No changes`: **the memory moved and nothing was lost.**
- **The lock demo** (pair people up, two terminals each):
  1. Terminal 1: `terraform apply -var pod_limit=8`, **do not answer** the prompt.
  2. Terminal 2: `terraform plan` → `Error acquiring the state lock`, with `Who:` and `Operation: OperationTypeApply`.
  3. Terminal 1: type `no`. Terminal 2: `plan` works again.
- **Wow moment:** the lock error. Say: *"That red error is the system **protecting** you. This is what a 3 a.m. production accident looks like when it is stopped."*
- **Stumbles:** someone interrupted a run and the lock stays. `kubectl -n tfstate get lease`; only if you are **sure** nobody is applying, `terraform force-unlock <ID>`. Stress: *never casually.*
- **Honest note to say out loud:** "Here the backend is a Kubernetes Secret. A real company uses a cloud storage bucket with locking. The *idea* is identical."
- **Check questions:**
  1. Why can't state live only on a laptop? *Loss, and no sharing.*
  2. What does the lock prevent? *Two people applying at once and corrupting state.*
  3. When is `force-unlock` acceptable? *Only when you are certain no run is active (for example a crashed one).*
- **Bridge:** "We have one environment. Copy-pasting `main.tf` three times is how drift starts. Let's fix that."

### Stage 5: Modules, three environments, and `moved` (30 min)
- **Goal:** modules, `for_each`, **`moved`** (refactor without rebuilding), `tfvars`.
- **Say:** "A module is a folder of Terraform you call like a function. `for_each` calls it once per environment in a map."
- **Do:** create `modules/environment/` with everything from Stage 3; call it from `main.tf` with `for_each`; add `moved` blocks; `terraform init` ("Initializing modules"); `plan`.
- **Predict (the big one, take votes):** "We just moved *everything* into a module. Will Terraform rebuild dev?" *No: `Plan: 0 to add, 0 to change, 0 to destroy` with `has moved to module.environment["dev"]`. Dev was moved, not rebuilt.*
- **The "what if I had not" demo:** `mv moved.tf moved.tf.off && terraform plan`, then **put it back immediately** (`mv moved.tf.off moved.tf`). It shows `4 to add, 4 to destroy`. Say: *"Same code, no `moved`: it would have destroyed dev and rebuilt it. One small block saved us."* **Never apply this plan.**
- **Three environments:** write `terraform.tfvars` (`dev` 6, `staging` 10, `prod` 20). `plan` → `8 to add` (staging and prod, 4 things each). Apply, `yes`. Then `kubectl get ns -l z2h/owner` and `kubectl get resourcequota -A`.
- **Wow moment:** three namespaces and quotas of 6, 10, 20 from **data, not code**. "Same blueprint, different size."
- **Stumbles:** a typo in the `moved` address makes the plan show destroy/create. Teach: *read the plan, fix the address, plan again.* Anyone lost: `solutions/stage-5/`.
- **Honest note:** "Other teams use a folder per environment or Terraform workspaces. One map is simplest to *see*; big companies often split state per environment for blast radius."
- **Check questions:**
  1. What does `for_each` do here? *Calls the module once per map entry.*
  2. What problem does `moved` solve? *Renaming or moving resources in code without destroying and recreating them.*
  3. How do dev and prod differ? *Only the values in the map (data), not the code.*
- **Bridge:** "A colleague built a namespace by hand months ago. Terraform has never heard of it."

### Stage 6: Adopt what already exists with `import` (15 min)
- **Goal:** `import` blocks; why "just write the resource" is not enough.
- **Say:** "It is real, it is in use, and Terraform does not know it exists. You must bring it under code without deleting it."
- **Do:** (learners play the colleague first: `kubectl create namespace ipl-legacy`, built by hand, outside Terraform). First the **naive way**: a plain `resource` block for `ipl-legacy` → `plan` says `1 to add` → `apply` fails with `namespaces "ipl-legacy" already exists`. Then the **right way**: an `import { to = ..., id = "ipl-legacy" }` block plus the resource with owner labels. `plan` → `1 to import`, a small update in place. Apply, `yes`.
- **Predict:** "Will Terraform delete the namespace and recreate it to add the labels?" *No: it is imported, then updated in place. Never deleted.*
- **Wow moment:** the naive attempt *failing* is the lesson. Do not skip it.
- **Say once:** "Before Terraform 1.5 this was a command, `terraform import ADDRESS ID`. The `import` block is the modern, reviewable version."
- **Check questions:**
  1. Why did the naive resource fail? *Terraform tried to create something that already exists; it did not know it was the same object.*
  2. What does `import` change? *It adds the existing object to state, so Terraform now manages it.*
- **Bridge:** "Platform is ready. Time to run the app."

### Stage 7: Deploy the app with Terraform and Helm (30 min)
- **Goal:** one tool for platform **and** application; per-environment sizing by data; a version change as a one-line plan.
- **Say:** "Terraform has a Helm provider. A `helm_release` installs a chart, so one tool describes both the platform and what runs on it."
- **Pre-flight (do it in the break before):** `./cloud-native-ops/projects/infra-factory/scripts/up.sh` builds the image in the cluster. Then copy the chart into `~/ipl-infra/chart`.
- **Do:** replace `versions.tf` and `variables.tf`, add `terraform.tfvars` and `app.tf`; `init`, `plan` (`3 to add`), `apply`. **Tell the room:** *"This one is silent for 1 to 2 minutes while it waits for the Pods. Silence is normal. Type `yes` first, then wait."*
- **Show the app:** `kubectl -n ipl-dev port-forward --address 0.0.0.0 svc/match-day 8083:80` (or the lab's port panel). The room sees **RCB batting at the Chinnaswamy**. Refresh a few times: *the "served by" Pod name changes but the scoreboard is identical. That is the platform working.*
- **Experiment 1:** dev `replicas = 1` → `2`; `plan` shows `"1" -> "2"`; `apply`, `yes`; `kubectl -n ipl-dev get pods` shows a second Pod. (The check accepts dev at 1 **or** 2.)
- **Experiment 2: a new version.** Build `1.0.1`, then `terraform apply -var image_tag=1.0.1` (plan says `3 to change`, one release per environment). `helm history match-day -n ipl-dev` shows two revisions: *Terraform's view and Helm's view agree.* Finish with a plain `terraform apply` to return to `1.0.0`.
- **Wow moment:** the browser page, and then changing the Pod count by editing **one number**.
- **Stumbles:** forgot `yes` → nothing built. `ImagePullBackOff` → `ensure-match-image.sh`. Page looks plain after an upgrade → the node cached an old image under the same tag (Kubernetes remembers images **by tag**: that is why we ship a *new* tag, `1.0.1`, never reuse one).
- **Check questions:**
  1. Who decides *how big* each environment is? *Data in `terraform.tfvars`, not the chart.*
  2. Why do we never deploy `latest`? *You cannot tell which version is running (and Stage 8 will refuse it).*
  3. What does `helm history` show that Terraform alone does not? *Release revisions: both tools' views agree.*
- **Bridge:** "Humans review plans, and humans miss things. Let's hire a robot inspector."

### Stage 8: A policy that refuses a bad plan (25 min)
- **Goal:** a plan is *data*; policy as code gates `apply` early and automatically.
- **Say:** "Terraform can print a plan as JSON. Policy as code (OPA/Rego, run by `conftest`) reads that JSON and applies your rules **before** anything is built."
- **Needs Docker.** No Docker in the room? Walk through the Rego file on screen and skip the run.
- **Do:** read `policy/plan.rego` together: three rules in near-plain English, each a `deny`: (1) every namespace names an owner and a cost centre, (2) never deploy an image called `latest`, (3) production runs at least two copies. Then: `terraform plan -out=tfplan`, `terraform show -json tfplan > plan.json`, run `conftest`: `0 failures`.
- **Sneak a mistake through (plan only, never apply):** `terraform plan -var image_tag=latest -out=tfplan`, turn it into JSON, run `conftest`: `FAIL ... the image tag is "latest"`, once per environment. **Nothing was built.**
- **Wow moment:** the red `FAIL` with a human sentence, *before* any change. Say: *"Cheap, early and automatic. That is the whole value."*
- **Stretch for fast finishers (your suggestion, not in the README):** write a fourth rule (for example, "no namespace named `default`").
- **Check questions:**
  1. Why check the plan and not the cluster afterwards? *Stopping a mistake before `apply` is cheaper than undoing it.*
  2. What does `deny` mean in a Rego rule? *"If this is true, refuse the plan, with this message."*
- **Bridge:** "In a company nobody applies from a laptop. Let's see who does."

### Stage 9: The same commands in a pipeline, with a human approval (optional, 30 min)
- **Goal:** a pipeline is *your own commands plus an approval*; apply the **saved** plan.
- **Say:** "Everything the pipeline does, you already typed." Use the table in the README: fmt+validate (Stage 1), plan (1 and 8), policy (8), 🙋 approval, `terraform apply tfplan`, verify (7).
- **If resources allow (about 3 GB):** `up.sh --pipeline`, then Jenkins at `http://localhost:8081` (`admin` / `z2h-jenkins`) → **infra-terraform** → **Build with Parameters**. Try `ACTION=plan-only`, then `IMAGE_TAG=latest` (the policy refuses), then `plan-and-apply` and press **Approve**.
- **If not:** act it out on the whiteboard with the table. Ask: "Where would *you* put the human?" (Between `plan` and `apply`.)
- **Key sentence:** *"Apply the **saved** plan, so what was reviewed is exactly what runs."*
- **Check question:** Why `terraform apply tfplan` and not a fresh `apply`? *A fresh apply re-plans, and the world may have changed since the human approved. The saved plan is what they actually read.*

### Stage 10: Tear it down and prove it (10 min)
- **Goal:** clean destroy, then *verify* it is gone.
- **Say:** "Real teams must remove an environment cleanly and know it is gone."
- **Do:** `terraform destroy`, **read the list, then `yes`**. `kubectl get ns | grep ipl-` prints nothing. `terraform state list` prints nothing. Then `./cloud-native-ops/projects/infra-factory/scripts/cleanup.sh -y` removes the state store too (safe to run twice).
- **Wow moment:** "Everything we spent the day building, gone in one command, and we can rebuild it in five minutes from our files. *That* is the superpower."
- **Close:** read the **🏅 What you can now do** checklist from the README aloud and let people tick it.

---

## 5. Question bank (with crisp answers)

**"Why Terraform and not `kubectl apply`?"**
`kubectl apply` works only for Kubernetes objects and has no plan-with-state view. Terraform manages *anything* with a provider (clouds, DNS, databases, Helm releases) with one workflow: plan, apply, state. Here we use it on Kubernetes because it is free to try; the skills transfer to AWS, GCP and Azure.

**"Terraform vs Helm?"**
Different jobs. Helm packages and releases an application. Terraform describes *infrastructure and its settings*. Stage 7 shows them together: Terraform decides *where and how big*, Helm's chart decides *what an app is*.

**"Terraform vs Ansible?"**
Terraform is declarative ("this should exist") and tracks state, great for provisioning. Ansible is often procedural ("run these steps") and great for configuring machines. Many teams use both.

**"What about OpenTofu?"**
OpenTofu is a community fork of Terraform created after Terraform's licence changed in 2023. Commands and files are nearly identical, so what learners practise here transfers.

**"What if I lose the state?"**
Terraform forgets what it built and may try to create everything again (or conflict with what exists). That is why state lives in a shared, backed-up backend, and why `import` exists as the recovery tool.

**"Is state secret?"**
It can contain secrets in plain text (passwords, tokens that resources return). Treat state like a password file: restrict access, encrypt the backend, never commit it to Git.

**"Why did Terraform want to destroy my resource?"**
Almost always: a change to something that is its **identity** (like a namespace name, which cannot be edited), or a renamed resource without a `moved` block. Read the line with `forces replacement` or `must be replaced`.

**"What is the difference between a module and a variable?"**
A variable is one input. A module is a whole reusable folder of resources, with its own inputs and outputs, called like a function.

**"Why `for_each` and not `count`?"**
`for_each` gives every item a *name* (`["dev"]`, `["prod"]`), so removing one does not shuffle the others. `count` uses numbers, so deleting item 1 can renumber items 2 and 3 and trigger rebuilds.

**"Workspaces or folders per environment?"**
Both are used. Workspaces share code and keep a state per workspace; folders (or repos) per environment give stronger isolation. Teams with strict production controls usually separate state per environment. We used one map and one state because it is the simplest to *see*.

**"How do I do this on AWS?"**
Same loop, different provider block (`aws` instead of `kubernetes`) and a bucket for state. Lab **O06** in this track shows the managed-Kubernetes version.

**"Can Terraform detect drift continuously?"**
`plan` detects it when you run it. Many teams schedule a nightly `plan` in a pipeline and alert if it shows changes.

**"Should I ever run `terraform apply -auto-approve`?"**
In a pipeline that applies a **saved, reviewed** plan, yes, because the human approval happened earlier. On a laptop against production, no. The `yes` prompt is a safety feature.

**"What is `terraform fmt` for?"**
It rewrites files into the standard style so diffs are small and arguments about spacing never happen.

**"What if two teammates change the same thing?"**
The lock stops simultaneous *applies*. For simultaneous *edits*, use Git: review the code, then run the plan on the merged result.

**"Why is the first `init` slow?"**
It downloads provider plugins from the registry. A restricted network blocks it (`Failed to query available provider packages`): switch network or use a local kind cluster.

**"Why must I type `yes`, not `y`?"**
Deliberate: a destructive tool should not accept an accidental keystroke.

---

## 6. Facilitation tips (energy, pace, and the "stuck" problem)

- **Predict, then press Enter.** At every 🔮, ask for a hand vote, *then* run it. People remember the surprises, not the explanations.
- **Name the wow.** Say out loud, "This is the moment to remember," at: the `forces replacement` line (Stage 2), the drift diff (3), the lock error (4), `moved` saving dev (5), the failed naive import (6), the live page (7), the red `FAIL` (8).
- **Two speeds.** Fast finishers get a stretch task you give them (suggestions: a 4th policy rule, a new environment `qa` in the map, exploring `terraform state show`). Slower learners copy `solutions/stage-N/` and join the next stage; they lose nothing.
- **Pair people** for Stage 4 (the lock needs two terminals) and for reading plans aloud to each other.
- **Always read the plan out loud together.** Never say "let's just apply".
- **Keep one terminal on `kubectl get ns -w`** (or `kubectl get pods -A -w` from Stage 7) so the cluster visibly reacts.
- **Normalise errors.** Every `Error:` in this course is on purpose or in the "When something is not right" table. Say so.
- **Silence is data.** If nobody asks questions, ask one: "What would you do if this plan said `destroy` on prod?"
- **Do not rush Stage 2 and Stage 5.** They contain the two ideas that save careers: *read the plan* and *refactor without rebuilding*.

---

## 7. Mastery check (end of session, 10 minutes)

**Exit ticket** (answers in italics, read after they write):
1. Name the five commands in order. *`init`, `fmt`, `validate`, `plan`, `apply` (and `destroy` to remove).*
2. A plan says `forces replacement`. What do you do? *Stop, read it, understand what will be destroyed, and do not apply until you know it is safe.*
3. Where does Terraform's memory live, and what stops two people corrupting it? *State; here a Secret in `tfstate`, protected by a lock (a Lease).*
4. What did `moved` save us from? *Destroying and rebuilding dev during a refactor.*
5. Why is a policy check better than a code review alone? *It is automatic, early, and never tired.*

**Say-it-in-an-interview line** (have them rehearse it in pairs):
> "I define environments as Terraform modules driven by a map, with remote, locked state. I refactor with `moved`, adopt existing resources with `import`, deploy the app through the Helm provider, and gate every plan with policy before apply."

**Next step:** [Production Ready](../../production-ready/README.md) takes these environments and makes them survive a rush, a disaster and an audit.

---

## 8. If something breaks in the room

| Situation | Do this |
|---|---|
| A learner's cluster is broken or too small | pair them with a neighbour, or the [local kind guide](../../../../cicd-observability/local-cluster/README.md) for a local cluster |
| Nobody's `terraform init` works | the lab cannot reach the registry: switch network, tether a phone, or demo on your screen and let them follow along |
| Someone is a stage behind | `cp -r cloud-native-ops/projects/infra-factory/solutions/stage-N/. ~/ipl-infra/` (their previous stage's finished files) |
| Plan wants to destroy something unexpected | stop the room; read it aloud; usually a missing `moved` or a changed name; **never apply a plan you do not understand** |
| Everything is a mess | `./cloud-native-ops/projects/infra-factory/scripts/cleanup.sh -y`, then `up.sh --basic` and restart the stage from `solutions/` |
| `check.sh N` fails | read the `→` hint under each ✖; it names the exact command to look with |

**What has and has not been tested (be honest with attendees):** the whole Terraform journey runs in CI on a real kind cluster on every change. The optional Jenkins pipeline stage (9) and the live look of the page on every lab flavour (Killercoda, iximuz, minikube, Docker Desktop) are checked less often: if something looks different on your lab, treat it as a learning moment and tell the course maintainer.

---

## 9. One-page cheat sheet (print this)

```
terraform init                      download plugins, set up the backend
terraform fmt -recursive            tidy the files
terraform validate                  check the syntax
terraform plan                      show the drawing (change nothing)
terraform plan -out=tfplan          save the drawing
terraform apply                     build it (type  yes)
terraform apply tfplan              build exactly the saved drawing
terraform output                    read the results
terraform state list                what Terraform thinks it built
terraform state show ADDRESS        one object, in detail
terraform init -migrate-state       move the notebook to a new place
terraform destroy                   remove it all (read the list, type  yes)
```

| Symbol in a plan | Meaning |
|---|---|
| `+` | will be created |
| `~` | will be changed in place |
| `-` | will be destroyed |
| `-/+` | will be destroyed and created again (**read carefully**) |

**The five stops:** *read the plan · type the full `yes` · never apply what you don't understand · state is sacred · a hand-edit is drift.*
