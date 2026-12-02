# ScratchGPT

A chat assistant that runs a real language model entirely in Scratch blocks. It needs TurboWarp; the project is far too large for scratch.mit.edu.

## Open it

[Open in TurboWarp](https://turbowarp.org/embed?project_url=https://media.githubusercontent.com/media/pavankay/scratchgpt-play/main/ScratchGPT.sb3&autoplay)

Editor view: `https://turbowarp.org/?project_url=https://media.githubusercontent.com/media/pavankay/scratchgpt-play/main/ScratchGPT.sb3`

- Use Chrome or Edge on a desktop or laptop. It downloads about 257 MB and uses about 2 GB of memory, so phones and tablets will not manage it.
- After the download it takes about 10 seconds to start, then writes a few tokens per second.
- TurboWarp asks before the project fetches a web page (web search) or saves a file. Web search can be switched off in the sidebar.

## What it can do

Short code in Python, JavaScript and other languages, simple facts, basic chat, and exact arithmetic. It is a very small model, so long answers, reasoning and research are weak.

## Credits

- Model: [Qwen2.5-Coder-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct) by Alibaba Cloud, Apache 2.0 licence. The weights were reduced to 4 bits each and packed into Scratch lists.
- Fonts: Arimo (Apache 2.0) and JetBrains Mono (SIL Open Font License 1.1).
- Runs on [TurboWarp](https://turbowarp.org/).
