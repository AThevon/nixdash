# update-website

Updates the official nixdash-site website after changes to the nixdash package.

## Instructions

Follow these steps:

### 1. Review the recent nixdash changes

- Read the recent commits with `git log --oneline -10`
- Spot the important changes (new features, bug fixes, behavior changes)
- Read `nixdash.sh` and the modules in `lib/` to understand the current features
- Read `README.md` for the current package documentation

### 2. Go to the nixdash-site project

- Go to the `../nixdash-site` folder (relative to the current nixdash project)
- Check that you are on the main branch and that the repo is up to date with `git pull`

### 3. Create a branch for the changes

- Create a new branch with a descriptive name based on the changes, for example `update-docs-v0.x.x` or `sync-website-[feature]`

### 4. Update the website

Review and update the following files according to the changes found:

**Constants** (`src/lib/utils/constants.ts`):
- Update the version in `SITE_CONFIG`
- Update the `FEATURES` if needed
- Update the `SHORTCUTS` if they changed
- Update the `INSTALL_COMMANDS`

**Homepage** (`src/app/page.tsx` and the components in `src/components/landing/`):
- Update the terminal demo (`TerminalDemo.tsx`) if the hub menus changed
- Check that the feature cards match the current features

**Documentation** (`src/app/docs/`):
- `page.tsx` - general overview
- `installation/page.tsx` - install instructions
- `commands/page.tsx` - command documentation
- `configuration/page.tsx` - configuration options
- `shortcuts/page.tsx` - keyboard shortcuts
- `faq/page.tsx` - frequently asked questions

### 5. Check the build

- Run `npx next build` and check that there are no errors

### 6. Commit and push

- Commit with a clear message describing the updates
- Push the branch to the remote

### 7. Create the pull request

- Use `gh pr create` to create a PR
- The title must be descriptive (e.g. "docs: sync website with nixdash v0.3.0")
- The body must list the changes made to the website

## Important notes

- Follow the MASTER.md (design system) of the nixdash-site project
- Always check that the website builds before creating the PR
- Do not change the style or the design unless explicitly asked
- Focus on content and documentation
- Return the PR URL at the end
