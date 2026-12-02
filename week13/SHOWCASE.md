# Add your project to the class showcase

**Thursday 3 December 2026. Afternoon project support: V1102 and V1121.**

The [live showcase](https://sd5913.github.io/projects-2026/) links to your
project's source and, when available, its playable demo, recording or download.
Each team already has a card in
[sd5913/projects-2026](https://github.com/sd5913/projects-2026).

> Your day is done when I merge your project's PR into the showcase-repo

Submit **one pull request per team**. The instructor reviews and merges it;
respond to any requested changes on the same branch.

## 1. Find your existing card and create a branch

Open [`projects/`](https://github.com/sd5913/projects-2026/tree/main/projects)
and find the YAML file whose `repo` matches your team's project. Keep that
`repo` value unchanged. Update your existing card rather than adding a second one.

Start from `main` and create a branch such as `your-project/showcase`. If GitHub
does not let you create a branch in the class repository, fork the repository
and create the branch in your fork instead. The whole contribution can be made
in GitHub's browser interface.

## 2. Tell a visitor what they can do

Update the title and a short description. Describe the interaction or outcome,
not only the technologies you used. For example:

```yaml
repo: sd5913/No-Idea-project
title: Elemental Journey
description: Reshape a puzzle world using four elements.
action: play
link: https://sd5913.github.io/No-Idea-project/
```

This is the showcase README's example; edit your own team's file and links.
Use `play`, `watch` or `download` with a public HTTPS link. Have a teammate open
the link while signed out. State any account, camera, second-player or platform
requirement in the description. The showcase hosts the card; your team hosts
the actual demo or download.

If there is no public demo yet, omit **both** `action` and `link`. The card will
still link to the source. Keep the description honest about what is available.

## 3. Add an optional thumbnail

On the same branch, upload your own JPG, PNG, WebP or AVIF under **2 MB** to
[`assets/`](https://github.com/sd5913/projects-2026/tree/main/assets). Use a unique,
lowercase filename based on the project, then set its exact path and alt text:

```yaml
image: assets/elemental-journey.webp
image_alt: A tiny explorer on a jungle pathway.
```

Use artwork you have permission to publish. If you do not have an image, omit
**both** `image` and `image_alt` to keep the default artwork. Optional `credits`
are public: agree the credit line with your team and exclude student IDs,
private links and credentials.

## 4. Open the pull request

In [Pull requests](https://github.com/sd5913/projects-2026/pulls), choose
**New pull request**. The base must be **sd5913/projects-2026:main**; compare
with your working branch. From a fork, choose **compare across forks** and
select your fork and branch.

Use a title such as **Update showcase card: Elemental Journey**. In
**Files changed**, check that you changed only your team's YAML and optional
thumbnail. Include a demo link if available and anything the reviewer needs to try it.

Wait for **Validate cards and build**. If it fails or the instructor requests a
change, commit the fix to the same branch; the same PR updates automatically.
The workflow's `showcase-preview` artifact is a downloadable preview, not a
public deployment. Leave the merge to the instructor.

## 5. Check the merged result

After the instructor merges the PR and the Pages deployment completes, open the
live showcase and check your card and link. The instructor's merge is today's
completion checkpoint.

Continue the final fixes recorded with your tutor. Keep your existing Canvas
project-repository submission current. The group-project deadline remains
**Sunday 6 December 2026, 23:59 HKT**, with the existing 40% weighting and
25/50/25 idea/code/execution rubric.

## Authoritative instructions

Follow the showcase's [current contribution instructions](https://github.com/sd5913/projects-2026#update-your-teams-card)
if its schema or validation changes. This guide was checked against showcase
main `9b8c1780630aea5dd8aef2c31fa8765db00e60dd` on 2 December 2026.
