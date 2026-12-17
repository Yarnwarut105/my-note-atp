# ATP Rhizome — Note Repository Template

This repository is a starter template for participating in ATP Rhizome, a shared reading space built from public Markdown Notes stored in GitHub repositories.

## Get started

1. Click **Use this template** and create your own public repository.
2. In your new repository, open **Settings → General → Topics** and add the topic `atp-rhizome`.
3. Write your Notes as Markdown files inside the `notes/` directory.
4. Add a frontmatter block to each Note:

   ```yaml
   ---
   title: My Note
   author: Your GitHub username
   type: note
   status: published
   ---
   ```

5. Commit and push your Notes to your repository.

## Link Notes

Use standard Markdown links with the full GitHub URL to another Note:

`[Related idea](https://github.com/OWNER/REPOSITORY/blob/main/notes/FILE.md)`

The Hub can resolve links when both repositories are discovered by ATP Rhizome.

## How the graph uses your repository

The Hub discovers public repositories with the `atp-rhizome` topic. It collects Note metadata and links to build the graph. The graph data does not contain the full Note body; the Viewer loads a Note's Markdown when a reader selects that Note.

## Privacy and copyright

Participating repositories are public. Setting `status: draft` excludes a Note from the graph, but does **not** make the committed file private. Do not commit private journals, passwords, personal information, or confidential material.

Write original interpretations and commentary. Do not publish copyrighted chapters or substantial copyrighted source text.

See [CONTRIBUTING.md](CONTRIBUTING.md) for Note-writing conventions.
