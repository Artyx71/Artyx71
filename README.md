# Andrey Gabaraev

**Frontend Engineer · React · TypeScript · Next.js**  
Open to remote roles · [Резюме](https://artyx71.github.io/ARTYX/resume/) · [Résumé](https://artyx71.github.io/ARTYX/en/resume/) · [Telegram](https://t.me/artyx71)

I build React and TypeScript interfaces for real-time applications. My production work includes SaaS scheduling and audio features, Electron kiosks and payment terminal integrations over JSON-RPC.

In my own projects, I integrate AI into [learning tools](https://github.com/Artyx71/educatioHarness) and build [checks for coding agents](https://github.com/Artyx71/Bridge).

**[Try two browser demos](https://artyx71.github.io/Artyx71/lab.html)** · **[Engineering notes 🇷🇺](https://github.com/Artyx71/Artyx71/blob/main/CASES.md)** · **[Project directory](https://github.com/Artyx71/Artyx71/blob/main/PROJECTS.md)**

## AI in my projects

**[educatioHarness](https://github.com/Artyx71/educatioHarness) · React, TypeScript, Tauri**  
Learners can turn a goal into a study plan, practice a topic and get feedback on their answers. I integrated the OpenAI Responses API and Codex SDK, streamed responses and validated each result with Zod before passing it to the UI. [See the integration →](https://github.com/Artyx71/educatioHarness/blob/master/agent-runtime/src/main.ts)

**[Bridge](https://github.com/Artyx71/Bridge) · TypeScript, Codex CLI, SQLite**  
I built a dashboard to track coding agents across isolated Git worktrees and resume interrupted tasks. When a QA agent reports success, the runner checks the evidence from the required commands before accepting the result. [See the verification logic →](https://github.com/Artyx71/Bridge/blob/main/src/runner.ts#L117)

## Open source

| Accepted changes | What I fixed |
| --- | --- |
| [BlockNote](https://github.com/TypeCellOS/BlockNote/pull/3316) | Preserved surrounding text and formatting when editing part of a link in React. |
| [Neovim](https://github.com/neovim/neovim/pull/42768) | Kept iterators from treating `false` as the end of a sequence. |
| [curl](https://github.com/curl/curl/commit/3f684481b82e3f7ccbf61f79afb96fb4f0c67b60) | Fixed HTTP header termination checks and added regression tests. |
| [libgit2](https://github.com/libgit2/libgit2/pull/7474) | Added a missing working-directory check during submodule setup. |

Other proposals include [React’s `act()` warnings](https://github.com/react/react/pull/38166), [VueUse timers](https://github.com/vueuse/vueuse/pull/5712) and [Next.js font styles](https://github.com/vercel/next.js/pull/96350). [All 18 PRs and their status →](https://github.com/Artyx71/Artyx71/blob/main/CONTRIBUTIONS.md)

## Selected work

**[LiveStyleSync](https://github.com/Artyx71/livestylesync) · CSS tooling**  
Edit a style in the browser, write it back to source and export a Playwright regression test.  
[How I built the Vite plugin · Habr, RU](https://habr.com/ru/articles/1041454/) · [Try the responsive layout challenge →](https://artyx71.github.io/Artyx71/lab.html#css)

**[ARTYX · Watch the 48-second dive](https://artyx71.github.io/ARTYX/work/artyx/#showreel-heading) · WebGL portfolio**  
Dive past a humpback whale, enter a shipwreck or follow the seafloor to 115 metres. [Interactive dive](https://artyx71.github.io/ARTYX/) · [Source](https://github.com/Artyx71/ARTYX)

| [![Humpback whale under the ice](https://raw.githubusercontent.com/Artyx71/ARTYX/main/docs/readme-media/whale-after.webp)](https://artyx71.github.io/ARTYX/work/artyx/#showreel-heading) | [![Research vessel](https://raw.githubusercontent.com/Artyx71/ARTYX/main/docs/readme-media/ship-after.webp)](https://artyx71.github.io/ARTYX/work/artyx/#showreel-heading) | [![The rift](https://raw.githubusercontent.com/Artyx71/ARTYX/main/docs/readme-media/rift-after.webp)](https://artyx71.github.io/ARTYX/work/artyx/#showreel-heading) |
| :---: | :---: | :---: |
| 10 m · Ice shelf | 43 m · Shipwreck | 115 m · Rift |

**[ByteDojo](https://github.com/Artyx71/ByteDojo) · Browser terminal**  
Practice Vim, Git and shell navigation in a simulated filesystem. [Play the first five Vim moves →](https://artyx71.github.io/Artyx71/lab.html#vim)

**[RustTranslate](https://github.com/Artyx71/RustTranslate) · [Читать книгу на русском](https://artyx71.github.io/RustTranslate/book/introduction/)**  
I built a searchable, 111-page Russian edition of *The Rust Programming Language* with local reading progress and upstream change tracking, drawing on the [rust-lang-ru translation](https://github.com/rust-lang-ru/book).

**EIRONA · Private project**  
I’m building an Ossetian language course with interactive lessons, spaced review and progress recovery using React, TypeScript and Rust.
