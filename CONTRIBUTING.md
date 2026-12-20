# Contributing to Chord Documentation

Thank you for helping improve the Chord documentation! We are especially looking for clean, educational examples for the **Examples** section.

## Contributing Examples

If you want to add an example to the docs:

1. **Verify your code runs first:**
   Test your `.chr` file locally using `chord play <file.chr>` before submitting.

2. **File location:**
   Create a Markdown file in `src/content/docs/examples/<example-name>.md`. (Standalone `.chr` files are not accepted on the documentation site).

3. **Required frontmatter:**
   Include standard Starlight frontmatter at the top of your page:
   ```markdown
   ---
   title: Your Example Title
   description: A one-sentence summary of what this example demonstrates.
   ---
   ```

4. **Code fences:**
   Wrap your Chord code in ` ```chord ` blocks so that syntax highlighting applies.

5. **Explain the concept:**
   Provide a brief explanation of what the example demonstrates (e.g., specific `note`/`chord` patterns, algorithms, or stdlib features). Code dumps without an explanation will be asked for revisions.

## Reporting Bugs & Typos

- Found a bug in Chord itself? Open an issue on the [Chord repository](https://github.com/chord-language/chord/issues).
- Found a typo, broken link, or documentation error? Feel free to open a quick [Pull Request](https://github.com/chord-language/chord-language.github.io/pulls).

## Local Development

Test your changes locally before submitting a PR:

```bash
git clone https://github.com/chord-language/chord-language.github.io.git
cd chord-language.github.io
npm install
npm run dev
```
