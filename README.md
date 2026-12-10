<a href="https://aiworklab.com">
  <img src="assets/profile-banner.png" alt="aiworklab. Open-source coding agent with explain-to-merge. Ship code with agents. Keep the craft. Before a big merge, you explain the change in your own words. Out now, one-command install, open source under MIT, bring your own model." width="100%">
</a>

<p align="center">
  <a href="https://aiworklab.com/get-started.html"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/product.html">How it works</a> &nbsp;·&nbsp;
  <a href="https://github.com/ai-worklab/aiworklab">Source</a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/research.html">Research</a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/security.html">Security</a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/about.html">About</a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/blog.html">Blog</a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/careers.html">Careers</a> &nbsp;·&nbsp;
  <a href="https://aiworklab.com/contact.html">Contact</a>
</p>

<p align="center">
  <a href="https://aiworklab.com"><img alt="Website: aiworklab.com" src="https://img.shields.io/badge/website-aiworklab.com-14171E?style=flat-square"></a>
  <a href="https://github.com/ai-worklab/aiworklab"><img alt="aiworklab: open source, MIT" src="https://img.shields.io/badge/aiworklab-open%20source%20%C2%B7%20MIT-F2EDE2?style=flat-square&labelColor=14171E"></a>
  <a href="https://github.com/ai-worklab/aiworklab/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/ai-worklab/aiworklab?style=flat-square&label=release&color=E8A33D&labelColor=14171E"></a>
  <a href="https://github.com/anomalyco/opencode"><img alt="Built on OpenCode" src="https://img.shields.io/badge/built%20on-OpenCode-FFE6B8?style=flat-square&labelColor=14171E"></a>
</p>

## About AI Work Lab

Coding agents make engineers faster and, quietly, worse at the job. We study that gap, and we build **aiworklab**: an open-source coding agent for your terminal that adds one rule. Before the agent merges a big change into your main branch, you explain the change in your own words, and your model checks the explanation against the diff. Ship code with agents. Keep the craft.

| | |
| --- | --- |
| **Install** | One command on macOS, Linux or Windows (in Git Bash). [Install guide](https://aiworklab.com/get-started.html) |
| **Sign in** | Your ChatGPT, Claude or GitHub Copilot plan, an API key, or a local model |
| **Cost** | Free and open source under MIT. No account with us |
| **Built in** | Delhi and San Francisco |

---

## aiworklab · out now, open source

<a href="https://github.com/ai-worklab/aiworklab">
  <img src="assets/cli-card.png" alt="aiworklab CLI. Explain it. Then merge it. A coding agent for your terminal: before it merges a significant change, you explain it in your own words and your model checks you against the diff. curl -fsSL https://aiworklab.com/install | bash" width="100%">
</a>

```sh
curl -fsSL https://aiworklab.com/install | bash
```

Then run `aiworklab` in any project and sign in. To fetch the installer straight from GitHub instead:

```sh
curl -fsSL https://raw.githubusercontent.com/ai-worklab/aiworklab/main/install | bash
```

**[aiworklab](https://github.com/ai-worklab/aiworklab)** is OpenCode, the open-source coding agent, with explain-to-merge built in. It reads your code, edits files, runs commands and works with the model you choose.

- **Explain-to-merge.** When the agent runs `git merge` into a protected branch, `git push` to one, `gh pr merge` or `glab mr merge` on a change of 30 lines or more, it waits for you to explain the change in two or three sentences.
- **Checked by your model.** Your explanation and the diff go to the model your session already uses. A vague or wrong explanation gets a hint about what it misses, not the answer, and you get three tries.
- **Force-merge, on the record.** You can always skip with a short reason. Every decision is logged in a file on your computer.
- **Your plan, your provider.** On first launch, sign in with ChatGPT, Claude (through Claude Code) or GitHub Copilot, or use an API key for Anthropic, OpenAI, Google, OpenRouter and more, or a local model. Prompts go straight to your provider; nothing comes to us.
- **Built in public.** Free software under MIT. GitHub Actions builds every release, and the installer checks each download against its SHA-256 checksum.

[Install guide](https://aiworklab.com/get-started.html) · [How explain-to-merge works](https://aiworklab.com/product.html) · [Source code](https://github.com/ai-worklab/aiworklab) · [Releases](https://github.com/ai-worklab/aiworklab/releases) · [Report a bug](https://github.com/ai-worklab/aiworklab/issues)

---

## Research

We study what happens to engineering skill when agents write the code, and which measurements predict it. Explain-to-merge came out of that work.

[Research overview](https://aiworklab.com/research.html) · [The comprehension gap](https://aiworklab.com/research-1.html) · [Metrics that predict](https://aiworklab.com/research-3.html) · [Publications](https://aiworklab.com/publications.html) · [People](https://aiworklab.com/people.html)

---

## Security and privacy

- [Security](https://aiworklab.com/security.html): how releases are built and checked, what the agent can do, and where your sign-ins are kept.
- [Privacy policy](https://aiworklab.com/privacy.html): aiworklab has no account, no analytics and no telemetry. [Terms](https://aiworklab.com/terms.html).
- Found a vulnerability? Write to [security@aiworklab.com](mailto:security@aiworklab.com) rather than opening a public issue.

## Careers

[See open roles at AI Work Lab →](https://aiworklab.com/careers.html)

## Contact

| | |
| --- | --- |
| Email | [team@aiworklab.com](mailto:team@aiworklab.com) |
| Bugs and requests | [GitHub issues](https://github.com/ai-worklab/aiworklab/issues) |
| Address | aiworklab, LG-41, A 2/3, Lusa Tower, Azadpur, Delhi 110033, India |
| Elsewhere | [Website](https://aiworklab.com) · [GitHub](https://github.com/ai-worklab) · [LinkedIn](https://linkedin.com/company/aiworklab) |

The website's source is in [`website/`](website), ready to drop onto Netlify.

---

<sub>aiworklab is free software under the MIT License, based on OpenCode (MIT). aiworklab is not affiliated with or endorsed by Anomaly or the OpenCode project, or by the makers of the other products named here.</sub>
