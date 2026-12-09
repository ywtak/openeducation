# Contributing

Thanks for helping make education free! Here's everything you need.

## What you can contribute

- **New lessons**: a topic explained clearly, with examples
- **Exercises**: practice problems, ideally with solutions
- **Fixes**: typos, mistakes, unclear explanations
- **Ideas**: [open an issue](../../issues/new/choose) to suggest a topic or report an error

## Rules for content

1. **Only upload what you have the right to share.** Your own work, or material that is already openly licensed (say which license and credit the author). No scanned textbooks or teachers' handouts without permission.
2. **Be accurate.** If you're unsure about something, say so in your pull request.
3. **Be clear.** Write for a student seeing the topic for the first time.
4. **Use the [lesson template](TEMPLATE.md)** for new Markdown lessons (it's a guide, not a strict rule).

## Where to put files

```
subject/topic-name/lesson-name.md
```

- Pick the right subject folder: `math`, `physics`, `chemistry`, `biology`, `history`.
- Make a folder for the topic if it doesn't exist yet.
- Lowercase names with dashes: `chemistry/acids-and-bases/ph-scale.md`.
- Markdown (`.md`) is preferred because it's easy to edit and review. PDFs are welcome too.
- Math formulas: write them in LaTeX between `$...$` (inline) or `$$...$$` (block). GitHub renders them.

## How to submit

### Easiest: on the GitHub website (no installation needed)

1. Go to the folder where your file belongs.
2. Click **Add file → Upload files** (or **Create new file**).
3. At the bottom, choose **"Create a new branch and start a pull request"**.
4. Describe what you added and click **Propose changes**.

### With Git (if you're comfortable with it)

```bash
git checkout -b add-ph-scale-lesson
# add your files
git add .
git commit -m "Add pH scale lesson (chemistry)"
git push -u origin add-ph-scale-lesson
```

Then open a pull request on GitHub.

## What happens next

A maintainer reviews your pull request, may suggest changes, and merges it once it's ready. Your pull request is automatically labelled with its subject.

Please follow our [Code of Conduct](CODE_OF_CONDUCT.md).
