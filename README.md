# ScratchGPT

Real language models running entirely in Scratch blocks.

## The full one (TurboWarp only)

[Open in TurboWarp](https://turbowarp.org/embed?project_url=https://media.githubusercontent.com/media/pavankay/scratchgpt-play/main/ScratchGPT.sb3&autoplay)

A 494-million-parameter model (Qwen2.5-Coder-0.5B). It answers simple questions and writes short working programs in Python, JavaScript and other languages. It is far too large for scratch.mit.edu.

- Use Chrome or Edge on a desktop or laptop. It downloads about 257 MB and uses about 2 GB of memory, so phones and tablets will not manage it.
- After the download it takes about 10 seconds to start, then writes a few tokens per second.
- TurboWarp asks before the project fetches a web page (web search) or saves a file. Web search can be switched off in the sidebar.

## The Scratch edition

[scratch.mit.edu/projects/1446983135](https://scratch.mit.edu/projects/1446983135/), or the same project [on TurboWarp](https://turbowarp.org/1446983135), where it is more than 10 times faster.

A 5-million-parameter model (Veyra2-Blueberry-5M-Instruct) squeezed into Scratch's 5 MB project limit, in plain Scratch blocks with no extensions. It writes fluent sentences and is often wrong. The project file is in `scratch-edition/` (rename `.zip` to `.sb3`).

## Credits

- Models: [Qwen2.5-Coder-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct) by Alibaba Cloud and [Veyra2-Blueberry-5M-Instruct](https://huggingface.co/veyra-ai/Veyra2-Blueberry-5M-Instruct) by Veyra AI, both Apache 2.0. The weights were reduced to 4 bits each and packed into Scratch lists.
- Fonts: Arimo (Apache 2.0) and JetBrains Mono (SIL Open Font License 1.1).
- Runs on [TurboWarp](https://turbowarp.org/).
