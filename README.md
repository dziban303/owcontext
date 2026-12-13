# owcontext

*Context Builder for LLMs*

# ➣ [Click here to use the online version](https://dziban303.github.io/owcontext/)

## Overview

This is a simple tool to build up a context block for an LLM. Designed to be quick to use, easy to inspect, and convenient for assembling prompts from multiple sources. Initially designed for use specifically with [Obsidian](https://obsidian.md), but works with any markdown file that uses `## Headers`. 

Choose the source files you want, then select the headings you want, and it's all put together for easy copy-pasting. There's also a section where you can add any additional context, such as summaries from prior chats or instructions.

### Why?

1. Building prompts by hand is tedious.
2. It's especially taxing on a phone or tablet. You copy the parts you want from Obsidian or a text editor, paste it into your chat program (such as Open WebUI), go back to your source for more, and when you come back to Open WebUI, you find that Android has put the browser to sleep and you've lost your content.
3. The built-in knowledgebase and RAG/QA bot workflow in Open WebUI does not work great.

## GitHub Pages

The GitHub Actions workflow deploys the app on each push to `main`. It will be
available at <https://dziban303.github.io/owcontext/>.
