# Research Agent Handoff: lawen Repository Check

## Purpose

Use this handoff to determine whether the current repository is the correct app repository to continue building on for the restaurant discovery app called **lawen**.

## Current Repository Evidence

- Workspace path: `/workspace`
- Git repository remote: `https://github.com/Modie0/lawen`
- Current default branch at inspection time: `main`
- README contents:
  - The repository has a `README.md`.
  - The README currently contains only:
    ```md
    # lawen
    ```

## Current Repository State

At the time this handoff was created, the repository appears to be almost empty:

- No application source files were found.
- No `package.json`, framework config, backend code, database schema, UI files, or app routes were present.
- The only project-facing file found was `README.md`.
- The repository name and README title both support that this repo is named `lawen`.
- There is not enough code or documentation in this checkout to confirm from implementation details that it is specifically a restaurant discovery app.

## What Is Known

This is very likely the `lawen` repository because:

1. The GitHub remote URL ends in `/lawen`.
2. The README title is `lawen`.

## What Is Not Yet Confirmed

This checkout does **not** currently confirm:

1. Whether `lawen` is intended to be a restaurant discovery product.
2. Whether this repository is the latest or canonical repo for the app.
3. Whether product requirements, design work, data models, or previous implementation work exist elsewhere.
4. Whether there are missing branches, tags, submodules, external design docs, or unpushed local work that contain the actual app code.

## Research Tasks

Please investigate the following before deciding whether development should continue in this repository:

### 1. Confirm repository ownership and intent

- Check the GitHub repository description, topics, issues, pull requests, and project boards.
- Look for references to:
  - `lawen`
  - restaurant discovery
  - dining
  - food recommendations
  - nearby places
  - maps or location search

### 2. Inspect all remote branches and tags

- Determine whether app code exists on a non-`main` branch.
- Check for stale, prototype, or feature branches that may contain the real implementation.
- Check tags/releases for previous app states.

### 3. Search related repositories

- Look under the same GitHub owner/account for similarly named repos, for example:
  - `lawen-app`
  - `lawen-web`
  - `lawen-mobile`
  - `lawen-api`
  - `restaurant-discovery`
  - any repo with `food`, `dining`, `places`, or `discover` in the name.

### 4. Look for external product context

- Check any linked issues, planning docs, README references, design files, deployment links, or task descriptions that mention the intended product.
- If available, inspect Vercel projects or deployments associated with this repo to see whether an app was previously deployed.

### 5. Decide whether to continue here

Use the decision criteria below.

## Decision Criteria

Continue building in this repository if:

- The user confirms this is the intended `lawen` app repo, **or**
- GitHub metadata/issues/branches clearly indicate this is the canonical `lawen` restaurant discovery repository, **or**
- There is no other repo with stronger evidence and the user wants to start the app from this clean repo.

Do **not** continue building here without clarification if:

- Another repository contains existing `lawen` app code.
- Another repository has stronger evidence of being the restaurant discovery app.
- The current repository was created only as a placeholder or test repo.
- Product requirements or previous implementation work are found elsewhere and conflict with starting from this empty repo.

## Recommended Research Agent Output

Return a concise recommendation with:

1. Verdict:
   - `Correct repo`
   - `Probably correct repo`
   - `Unclear`
   - `Probably not correct repo`
2. Evidence supporting the verdict.
3. Any alternative repos or branches found.
4. Whether development should continue in this repository.
5. If continuing here, what context should be brought into the build phase.

## Suggested Next Step If This Is the Correct Repo

If the research confirms this is the correct place to continue, the next build agent should treat this as a near-empty starting point and create the app foundation from scratch, including:

- Product requirements for restaurant discovery.
- Tech stack selection.
- Initial app structure.
- Location/search experience.
- Restaurant data strategy.
- User flows and UI direction.

