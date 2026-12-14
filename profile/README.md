<p align="center">
  <a href="https://creativedevelopment.systems/"><img src="https://raw.githubusercontent.com/creative-development-tech/.github/main/profile/banner.png" alt="Creative Development: software from verified components" width="100%"></a>
</p>

<p align="center">
  <a href="https://os.creativedevelopment.systems/app.html"><img alt="Try the Desktop" src="https://img.shields.io/badge/Try_the_Desktop-no_sign--up-f2b23c?style=for-the-badge"></a>
  <a href="https://github.com/creative-development-tech/community/discussions"><img alt="Discussions" src="https://img.shields.io/badge/Community-Discussions-2f81f7?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/sponsors/creative-development-tech"><img alt="Sponsor" src="https://img.shields.io/badge/Sponsor-%E2%99%A5-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
  <a href="https://www.gnu.org/licenses/agpl-3.0.html"><img alt="AGPLv3" src="https://img.shields.io/badge/core-AGPLv3-3fb950?style=for-the-badge"></a>
</p>

### AI agents burn tokens retrying the same mistakes. We stop the waste before a model is called.

Creative Development builds software from components that have already been checked. Every request runs through deterministic gates first: known answers, cached results, and rules that stop a failing loop. Those cost **$0.00**. Only what's left goes to a model, and you pick which one: a local model, your own key from any provider, or none at all. Every result carries a **SHA-256 receipt** you can verify yourself.

```mermaid
flowchart LR
    A[Your request] --> B{Deterministic gates}
    B -- answered --> R[(Result + receipt<br/>$0.00)]
    B -- cache hit --> R
    B -- needs a model --> C{Your choice}
    C --> D[Local model]
    C --> E[Your own key]
    D --> R
    E --> R
```

<table>
<tr>
<td width="33%" valign="top">

**🧩 Verified components**<br/>
Small parts with declared inputs, outputs and checks, assembled instead of regenerated.

</td>
<td width="33%" valign="top">

**🧾 Receipts, not promises**<br/>
Each step is hashed, so you can check what ran, what it cost, and what it produced.

</td>
<td width="33%" valign="top">

**🔑 Your model, your call**<br/>
No lock-in. Use local models, any provider's key, or the no-model path.

</td>
</tr>
</table>

### Meet Agent Elmer™

<img align="right" src="https://creativedevelopment.systems/assets/agent-elmer-emblem-v3.jpg" width="120" alt="Agent Elmer">

Elmer is the assistant that ships with Creative Development. He handles the routine checks, explains what he did, and hands you the receipt. Say hello on X at [@AgentElmerAI](https://x.com/AgentElmerAI).

<br clear="right"/>

### Get involved

| | |
|---|---|
| 🖥️ **Try it** | [Open the Desktop](https://os.creativedevelopment.systems/app.html) in your browser. No account needed. |
| 💬 **Join a Circle** | [Software & Components](https://github.com/creative-development-tech/community/discussions/categories/software-components) · [AI & Formal Verification](https://github.com/creative-development-tech/community/discussions/categories/ai-formal-verification) · [Marketing & Storytelling](https://github.com/creative-development-tech/community/discussions/categories/marketing-storytelling) · [Ecosystem & Open Commons](https://github.com/creative-development-tech/community/discussions/categories/ecosystem-open-commons) · [Governance & Proposals](https://github.com/creative-development-tech/community/discussions/categories/governance-proposals) |
| 📝 **Propose a change** | [Open a Creative Improvement Proposal](https://github.com/creative-development-tech/community/issues/new?template=cip.yml) |
| 📚 **Read the work** | [Technical papers, articles and docs](https://creativedevelopment.systems/) |
| 🌱 **Back it** | [Founding seats](https://os.creativedevelopment.systems/pricing.html#founding), limited to 100 Member and 20 Pro, or [sponsor on GitHub](https://github.com/sponsors/creative-development-tech) |

<sub>The idea dates to the 2015 founding proposal, <i>Proposal For a Modern Software Ecosystem</i>.<br/>© 2026 Creative Development Systems. Creative Development™ and Agent Elmer™ are trademarks of Creative Development Systems. Open-source core under AGPLv3 · Commercial licenses available.</sub>
