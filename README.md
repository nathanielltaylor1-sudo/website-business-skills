# Website Business Skills

A personal Claude plugin marketplace for creating polished websites and product interfaces.

## Included skills

- **clone** — Recreate an existing UI from screenshots or a public page
- **functional-ui** — Build dashboards, forms, settings, and other app screens
- **marketing-ui** — Build landing pages and brand experiences
- **gsap** — Add timeline, scroll-trigger, and SVG animation
- **shadcn** — Build and maintain interfaces with shadcn/ui

## Install in Claude Cowork

1. Open Cowork → Customize → Plugins → Personal plugins → “+” → Add marketplace → Add from a repository.
2. Use this repository URL: `https://github.com/nathanielltaylor1-sudo/website-business-skills`
3. Install **business-tools**.
4. Type `/` to view the available skills.

After pushing changes to the default branch, choose **Update** for the marketplace to resync it.

## Repository structure

```text
.claude-plugin/
  marketplace.json
plugins/
  business-tools/
    .claude-plugin/
      plugin.json
    skills/
      clone/
      functional-ui/
      marketing-ui/
      gsap/
      shadcn/
```
