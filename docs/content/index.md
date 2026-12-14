---
layout: norn-landing.webc
permalink: /index.html
anchors: true
---

## How it works

Add a pair of markers to any file you want Weaver to manage. The block name matches a template's file name, so `footer.md` fills `weaver:footer`.

```html
<!-- weaver:footer:START -->
<!-- weaver:footer:END -->
```

On each run, Weaver:

1. Reads every `*.md` file in the `templates` directory.
2. Resolves the target repos: a list you name, or every repo in the org that isn't archived or a fork.
3. Fetches the target file in each repo, renders the templates with that repo's metadata, & replaces the content between the markers.
4. Pushes any change to a head branch & opens, or reuses, one pull request per repo.

Files without markers are left untouched, & markers inside fenced code blocks are treated as documentation.

## Tokens

The default `GITHUB_TOKEN` can't write to other repos. Pass a fine-grained personal access token or a GitHub App token scoped to the target repos through the `token` input.

## Templates

| Syntax                | Meaning                         |
| --------------------- | ------------------------------- |
| `{{ key }}`           | Value, HTML-escaped             |
| `{{{ key }}}`         | Value, raw, for URLs & Markdown |
| `{{#if key}}…{{/if}}` | Conditional inclusion           |

Every repo gets `repo.name`, `repo.full_name`, `repo.description`, `repo.url`, `repo.default_branch`, `repo.license`, `repo.language`, `repo.topics`, `org.name`, & `org.url`. Anything you pass through `variables` is merged on top.

Every input & output is listed in the [README](https://github.com/allonsy-studio/actions-weaver#inputs) & in [`action.yml`](https://github.com/allonsy-studio/actions-weaver/blob/main/action.yml).
