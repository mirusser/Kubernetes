1. Read the CKAD domains on the official page.
2. Work through  [Learn Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/?spm=a2ty_o01.29997172.0.0.737b55fbKkmlrU) and get a local cluster running with **kind** or **minikube**.
3. Spend most of your time in the official docs on:
    - workloads: Deployments, Jobs, CronJobs, StatefulSets, multi-container Pods, volumes
    - config/security: ConfigMaps, Secrets, ServiceAccounts, SecurityContexts, requests/limits/quotas
    - networking: Services, Ingress, NetworkPolicies
    - maintenance: probes, logs, debugging, API deprecations
    - deployment tooling: Helm and Kustomize.
4. Use the [kubectl-quick-reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) until common commands feel automatic.
5. Add **Helm basics**  and **Kustomize basics**
6. Do [CKAD-exercises](https://github.com/dgkanatsios/CKAD-exercises)
7. Finish with the [Killer.sh simulator](https://killer.sh/ckad) under timed conditions

If completely new to linux start here with free courses:
[introduction-to-linux](https://training.linuxfoundation.org/training/introduction-to-linux/)

[introduction-to-backstage](https://training.linuxfoundation.org/training/introduction-to-backstage-developer-portals-made-easy-lfs142/)

[kubernetes-basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/?spm=a2ty_o01.29997172.0.0.737b55fbKkmlrU)

---

Refs:

[kubectl-quick-reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

[CKAD-Certified-Kubernetes-Application-Developer](https://github.com/theplatformlab/CKAD-Certified-Kubernetes-Application-Developer)

Videos/yt channels:
- [Kubernetes YouTube Channel](https://www.youtube.com/@KubernetesCommunity)  Official project updates, KubeCon talks, deep dives|
- [TechWorld with Nana](https://www.youtube.com/@TechWorldwithNana) Clear CKAD-focused tutorials, exam tips, and cheat sheets|
- [Just me and Opensource](https://www.youtube.com/@justmeandopensource/videos)  Step-by-step CKAD scenario walkthroughs|
- [CNCF Webinar Library](https://www.youtube.com/@cncf/videos)  Recorded sessions on app design, networking, security|

---
## 2 week plan

## Week 1 — build the core

**Day 1 — exam map + environment**

- Read the [CKAD](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/?utm_source=chatgpt.com) domains and turn them into a checklist.
- Set up a local cluster with **kind** or **minikube**.
- Install `kubectl`, confirm context switching works, and practice basic commands: `get`, `describe`, `logs`, `exec`, `apply`, `delete`.
- Create a tiny “cheat habits” file: namespace switching, output formatting, `--dry-run=client -o yaml`, and `kubectl explain`.

Target outcome: your cluster works, and you can create and inspect resources without looking up every command. The CKAD blueprint is centered on application design/build, deployment, observability/maintenance, environment/config/security, and services/networking.

**Day 2 — Kubernetes Basics**

- Work through [Learn Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/?spm=a2ty_o01.29997172.0.0.737b55fbKkmlrU)start to finish.
- Focus on deploy, explore, expose, scale, and update.
- Repeat the exercises once from memory in your own cluster.

Target outcome: you can deploy an app, inspect Pods, expose it, scale it, and roll an update back and forth. The official tutorial is designed exactly around those fundamentals.

**Day 3 — core workloads**

- Practice `Pod`, `Deployment`, `Job`, and `CronJob`.
- Add `StatefulSet` and multi-container Pods.
- For each one: create from YAML, edit, scale if applicable, inspect status, and delete.
- Drill: “Given a short requirement, choose the right workload.”

Target outcome: you can tell when to use a Deployment vs Job vs CronJob vs StatefulSet, and create each quickly. These are part of the CKAD application design/build and deployment scope.

**Day 4 — configuration and app security basics**

- Practice `ConfigMap`, `Secret`, `ServiceAccount`, and `SecurityContext`.
- Create one app that reads config from env vars and another from mounted files.
- Add resource requests/limits.
- Read about quotas just enough to understand what they do and how they fail.

Target outcome: you can wire config and secrets into an app without hesitation, and you understand the common YAML fields you’ll edit under pressure. These are explicitly listed in the current CKAD scope.

**Day 5 — services and network exposure**

- Practice `ClusterIP`, `NodePort`, and headless Services.
- Do one simple Ingress example.
- Read the basics of `NetworkPolicy` and create at least one allow/deny example.

Target outcome: you can expose an app correctly and understand when traffic is failing because of Service, selector, port, or policy mistakes. Services, Ingress, and NetworkPolicies are part of the current CKAD scope.

**Day 6 — probes, logs, and debugging**

- Practice liveness, readiness, and startup probes.
- Break an app on purpose and debug it with `logs`, `describe`, `exec`, and event inspection.
- Do a few “find the issue” drills: wrong image, wrong port, bad selector, missing key in ConfigMap/Secret.

Target outcome: you stop panicking when something does not start. Observability, troubleshooting, and maintenance are all core CKAD areas.

**Day 7 — mini mock + cleanup day**

- Do a **90-minute self-made mock**:
    - create a Deployment
    - expose it with a Service
    - add a ConfigMap and Secret
    - add readiness/liveness probes
    - make one Job and one CronJob
    - patch one field without recreating everything
- Review everything you had to look up.
- Update your notes with the commands you keep forgetting.

Target outcome: by the end of week 1, you should be able to do most common tasks without reading full docs pages, only quick reference or `kubectl explain`. The kubectl quick reference and command docs are ideal for this style of drilling.

## Week 2 — speed, packaging, and exam simulation

**Day 8 — state and storage**

- Review volumes and persistent storage concepts.
- Practice mounting `emptyDir`, config-backed volumes, and one PVC-backed example if your local setup supports it.
- Revisit StatefulSet with storage.

Target outcome: you understand the storage-related YAML that can appear in application-focused tasks. Persistent volumes and volumes are part of the Kubernetes docs you should know for CKAD-style tasks.

**Day 9 — Helm basics**

- Install Helm if you have not already.
- Work through Helm intro/quickstart.
- Practice: add a repo, search, install a chart, upgrade it, inspect values, uninstall it.
- Do not go too deep into advanced templating yet.

Target outcome: you are comfortable using Helm operationally. Helm is in scope for CKAD, and the official Helm docs are among the allowed exam resources.

**Day 10 — Kustomize basics**

- Read the Kubernetes Kustomize task page.
- Practice bases/overlays, image/tag replacement, labels, and patches.
- Run `kubectl kustomize` and apply the rendered output.

Target outcome: you can read a `kustomization.yaml`, make small changes, and generate resources confidently. Kustomize is in the CKAD blueprint, and `kubectl` supports working with kustomizations directly.

**Day 11 — official docs speed day**

- Pick 15–20 random CKAD topics and force yourself to locate each answer in the official docs quickly.
- Practice with:
    - `kubectl explain`
    - quick reference
    - Kubernetes task pages
    - Helm docs navigation
- Time yourself on “find and execute” tasks.

Target outcome: you know not just the content, but also **where it lives**. That matters because the docs are available during the exam and fast lookup is part of the skill.

**Day 12 — CKAD-exercises day**

- Work through a large block of **CKAD-exercises**.
- Do not just read solutions. Attempt each task cold first.
- Mark weak areas by domain: workloads, config, security, networking, debugging, Helm.

Target outcome: you convert theory into repetition. This day should feel messy; that is where the learning happens. The exercise repo is a strong fit because it mirrors the practical areas emphasized by the CKAD blueprint.

**Day 13 — first full timed simulation**

- Do your first **Killer.sh** attempt under exam-like conditions.
- Treat it as real: timer on, no distractions, use docs only when needed.
- Afterward, spend more time reviewing mistakes than you spent taking the mock.

Target outcome: identify your time sinks. The official CKAD package includes simulator access, so this is the right point to use the first attempt after you already have a base.

**Day 14 — targeted repair + final timed set**

- Revisit only your weak spots from Day 13.
- Redo the hardest tasks by hand from scratch.
- Finish with either:
    - your second Killer.sh attempt, or
    - a 60–90 minute custom mock if you want to save the second simulator for later.

Target outcome: you finish the two weeks with confidence in the high-frequency tasks and a clear list of final polish items. Since CKAD is scored on practical task completion, the last day should be mostly execution, not reading.

## What to drill every day

Spend 10–15 minutes daily on these:

- `kubectl create ... --dry-run=client -o yaml`
- `kubectl explain`
- `kubectl logs`, `describe`, `exec`
- `kubectl set image`, `scale`, `rollout status`
- editing YAML quickly in your editor
- switching namespaces and finding the right resource fast. The quick reference and kubectl command docs are the best anchor for this repetition.

## By the end of the 2 weeks, you should be able to

- create and modify common workload YAML quickly
- expose apps and debug broken Services/Ingress
- use ConfigMaps, Secrets, ServiceAccounts, probes, and resource settings comfortably
- perform basic Helm and Kustomize tasks
- solve mixed hands-on tasks under time pressure using the official docs efficiently. Those capabilities line up directly with the current CKAD domain list and exam format.

---

NOW:
https://kubernetes.io/docs/tutorials/configuration/updating-configuration-via-a-configmap/
