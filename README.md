# Sabores del Sur: VariaMos SPL demo (GitHub Actions)

A software product line of restaurant websites. Each branch of the chain publishes
the variant it needs, derived and deployed with
[VariaMos](https://github.com/gugasito/VariaMosPLE): dine-in, delivery-only or full service.

Live site (after the first deployment): <https://tilininsano312.github.io/variamos-demo-restaurante/>

## What VariaMos reads

| Path | Read for |
| --- | --- |
| `.variamos/spl.json` | SPL descriptor: 7 artifacts, their dependencies and 3 profiles. |
| `artifacts/*.html` | HTML fragments assembled by the `static-site-v1` builder. |
| `.github/workflows/ci.yml` | Repository diagram: jobs, their order (`needs`), a matrix per branch and the packaged artifacts. |
| `.github/workflows/variamos-deploy.yml` | Deployment: publishes the tested build to GitHub Pages without rebuilding it. |

### Variability

| Feature (suggested name) | Artifact | Depends on |
| --- | --- | --- |
| **Sabores del Sur** (root) | `sabores-del-sur.base` (Sitio base) | — |
| Carta | `sabores-del-sur.carta` | base |
| Menú vegano | `sabores-del-sur.menu-vegano` | carta |
| Reservas | `sabores-del-sur.reservas` | base |
| Delivery | `sabores-del-sur.delivery` | base |
| Eventos privados | `sabores-del-sur.eventos` | base |
| Galería | `sabores-del-sur.galeria` | base |

| Profile | Artifacts |
| --- | --- |
| Local tradicional | base, carta, reservas, galería |
| Cocina delivery | base, carta, menú vegano, delivery |
| Restaurante completo | all seven |

## Demo script

1. **Diagram from the repository.** With no model open: *SPL Deployment → Connect project*,
   URL `https://github.com/TilinInsano312/variamos-demo-restaurante.git`, ref `main`,
   *Discover repository*. Pick a VariaMos language and create the draft diagram
   (artifacts, profiles, CI jobs, branch matrix and their links).
2. **Feature model.** Create a feature model with the features of the table above
   (use those names so the mapping review can suggest the links).
3. **Deployment target.** *Deploy from GitHub / GitLab*: GitHub, static website, this
   repository, branch `main`, public URL above. Validate with a fine-grained token for this
   repository (Contents and Actions: read and write).
4. **Connect and import.** *Connect project* → validate → choose a profile and the target → import.
5. **Mapping.** The review marks every selected feature without an artifact and suggests
   one (the root gets `Sitio base`, the others the artifact with the same name). Apply the
   suggestions; features outside the profile stay unselected.
6. **Plan → Derive and test → Deploy via GitHub Actions.** VariaMos pushes the tested build
   to `variamos/deploy/<target-id>`, runs `variamos-deploy.yml` with that commit and checks
   the manifest marker on the published page.

Changing the selection (for example adding *Menú vegano*) and deploying again publishes a new
variant; each release is a new commit on the deployment branch.
