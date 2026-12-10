# my-hugo-site

A static site built with [Hugo](https://gohugo.io/), currently configured to use the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme (with [Terminal](https://github.com/panr/hugo-theme-terminal) also available as a submodule).

## Prerequisites

- [Hugo](https://gohugo.io/installation/) (extended edition recommended)
- [Git](https://git-scm.com/)

## Getting Started

1. **Clone the repository with submodules:**

   ```bash
   git clone --recurse-submodules git@github.com:joleung/my-hugo-site.git
   cd my-hugo-site
   ```

   If you already cloned the repository without submodules, initialize them with:

   ```bash
   git submodule update --init --recursive
   ```

2. **Start the local development server:**

   ```bash
   hugo server -D
   ```

   The `-D` flag includes draft posts. The site will be available at `http://localhost:1313/` with live reload enabled.

## Usage

### Create a New Post

Generate a new Markdown post in `content/posts/` using the default archetype (`archetypes/default.md`):

```bash
hugo new content posts/my-new-post.md
```

New posts are created with `draft = true`. Set `draft = false` in the TOML front matter when ready to publish.

### Build for Production

Generate the static site into the `public/` directory:

```bash
hugo --minify
```

### Switching Themes

This repository includes two themes as Git submodules under `themes/`:

- `PaperMod` (active)
- `terminal`

To switch themes, update the `theme` value in `hugo.toml`:

```toml
theme = "PaperMod" # or "terminal"
```

To update themes to their latest upstream commits:

```bash
git submodule update --remote --merge
```

## Project Structure

```text
.
├── archetypes/     # Content templates (default TOML front matter)
├── assets/         # Assets processed by Hugo Pipes
├── content/
│   └── posts/      # Blog posts
├── data/           # Custom data files
├── i18n/           # Translation files
├── layouts/        # Custom template overrides
├── static/         # Static files copied directly to public/
├── themes/         # Git submodules (PaperMod, terminal)
└── hugo.toml       # Site configuration
```
