# owcontext

*Context Builder for LLMs*

# ➣ [Click here to use the online version](https://dziban303.github.io/owcontext/)

## Overview

This is a simple tool to build up a context block for an LLM. Designed to be quick to use, easy to inspect, and convenient for assembling prompts from multiple sources. Initially designed for use specifically with [Obsidian](https://obsidian.md), but works with any markdown file that uses `## Headers`. 

Choose the source files you want, then select the headings you want, and it's all put together for easy copy-pasting. There's also a section where you can add any additional context, such as summaries from prior chats or instructions.

### Why?

1. Building prompts by hand is tedious.
2. It's especially taxing on a phone or tablet. You copy the parts you want from Obsidian or a text editor, paste it into your chat program (such as Open WebUI), go back to your source for more, and when you come back to Open WebUI, you find that Android has put the browser to sleep and you've lost your context.
3. The built-in knowledgebase and RAG/QA bot workflow in Open WebUI **does not work great**.

### Features

1. Remembers loaded .md files, stored in-browser
2. Builds and selections are stored between sessions
3. Search/filter function to make finding your desired block easier
4. Character and token count estimations per block
5. Text area for additional context such as summaries from a prior session
6. One-click copying of the context block to the clipboard
7. Exporting context as a markdown file
8. Click nodes to add to context, ctrl-click to select *only* that node without child nodes
9. 'Reload' button to refresh markdown files if you make a change.
10. Presets for frequently-used context builds
    1. Export/Import feature to save context presets as a json file
11. Toggle to strip Obsidian markup from the context to turn `[[this]] and [this](https://this)` into `this and this`
12. Toggle to show which file a context block came from
13. Automatically ignores yaml frontmatter

### Future features?

1. ~~Search and filter headings across loaded files~~ *Done*
2. ~~Token count estimation for the assembled context~~ *Done*
3. ~~Save and restore context builds between sessions~~ *Done*
4. ~~One-click copy of the assembled context to the clipboard~~ *Done*
5. ~~Support for nested headings and finer-grained selection~~ *Done*
6. ~~Markdown export of a built context block~~ *Done*
7. Drag-and-drop reordering of context blocks

## GitHub Pages

The GitHub Actions workflow deploys the app on each push to `main`. It will be
available at <https://dziban303.github.io/owcontext/>.
