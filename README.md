sa-box-awx
==========

> ## ⛔ DISCONTINUED / OBSOLETE — role kept for reference only
>
> **This role is considered discontinued by the owner as of 2026-12-30.**
> It provisions AWX 11.1.0 (2020) via the legacy standalone installer
> (`installer/inventory` + `install.yml` with `use_docker_compose=True`) —
> an install path that no longer exists upstream and cannot be installed on
> any supported platform. Do **not** use this role for new provisioning.
>
> ### Evidence (verified live 2026-12-30)
>
> | Question | Finding |
> |----------|---------|
> | Legacy payload | docker + docker-compose + git + Node.js 8.x + clone `ansible/awx` @ **11.1.0**, then run the **old installer playbook** (`installer/inventory install.yml`, docker-compose standalone install) |
> | Standalone installer removal | `installer/` exists in AWX **17.1.0** (last tag that has it, early 2021), **404 from 18.0.0 onward** — upstream dropped the docker-compose installer with the 18.0 release (April 2021) |
> | Current upstream deployment model | AWX `INSTALL.md` (devel): since **18.0** the only supported install is the **AWX Operator on Kubernetes**. A `tools/docker-compose/` path remains but is explicitly *"Development"* only with *"no official published release"* |
> | AWX project status | Last release **24.6.1 (Jul 2, 2024)**; releases **paused** during a large-scale refactoring into a pluggable, service-oriented architecture (per upstream README caution) |
> | Ubuntu 24.04 | No `awx` package |
> | Debian 13 | No `awx` package (packages.debian.org fuzzy hits are `drawxtl`, unrelated) |
> | Rocky 9 / EPEL | No AWX server package — only `ansible-collection-awx-awx` (API client modules for managing an AWX server, not the server itself) |
> | Alpine 3.19 | No `awx` package |
> | One-box operator path | Only viable modern install = bootstrap a k8s cluster (k3s/minikube) + awx-operator (latest 2.19.1, Jul 2024) — a fundamentally different role (see below) |
>
> ### What a modern equivalent would look like (operator-based rewrite)
>
> AWX today ships **only** as the **AWX Operator on Kubernetes**. A faithful
> modernization would therefore not be a tweak of this role but a new one:
> bootstrap a single-node cluster on the target box (**k3s** or **minikube**,
> via the existing sa-box-k3s-style bootstrap pattern), install the
> **awx-operator** (OLM manifest or pinned release manifests), and apply an
> `AWX` CRD spec — `spec.hostname`, `admin_user`/`admin_password` secret,
> postgres via the operator's CRD-backed instance (or an external pg role),
> `AWX_ENABLE_PRIVELEGED_TASKS`/ee settings as needed — then expose the
> `awx-service` on `awx_host_port`. That is a Kubernetes-lifecycle role
> (cluster bootstrap + operator + CR), not a docker-compose-on-a-box role:
> different resource profile, different persistence model, different
> upgrade path. It has **not** been built here; the legacy approach below is
> preserved for historical reference only.
>
> ------------------------------------------------------------------------

[![Build Status](https://travis-ci.org/softasap/sa-box-awx.svg?branch=master)](https://travis-ci.org/softasap/sa-box-awx)


Example of usage:

Simple

```YAML

     - {
         role: "sa-box-awx"
       }


```

Advanced

```YAML

     - {
         role: "sa-box-awx"
       }


```



Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa-box-awx` role using the command


`
   ansible-galaxy install softasap.sa-box-awx
`

the role will be available in the folder `library/softasap.sa-box-awx`
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-box-awx"
       }

```




Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html 
