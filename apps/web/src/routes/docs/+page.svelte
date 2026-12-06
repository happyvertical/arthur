<script lang="ts">
  import PageShell from '../../lib/PageShell.svelte';
  import Seo from '../../lib/Seo.svelte';
</script>

<Seo
  title="Docs and help - Arthur"
  description="Getting started, FAQ, known issues and support for Arthur, an early open source desktop app."
  path="/docs/"
/>

<PageShell>
  <h1>Docs and help</h1>
  <p>
    Arthur is not released yet. There is no installer, so for now you can run it from source.
  </p>

  <h2>Getting started</h2>
  <p>You need Node 26 and pnpm 11. Clone <a href="https://github.com/happyvertical/arthur">the repository</a>, then:</p>
  <pre><code>pnpm install
pnpm dev:app</code></pre>
  <p>The app runs at <code>http://localhost:4910</code>.</p>
  <p>
    To give the assistant a key, copy <code>apps/app/.env.example</code> to <code>apps/app/.env</code>
    and set <code>ANTHROPIC_API_KEY</code>. Never commit <code>.env</code>. On first run, Arthur walks
    you through onboarding.
  </p>

  <h2>FAQ</h2>
  <h3>What is Arthur?</h3>
  <p>
    An open source desktop app for one person, the owner. It starts empty, and you shape a local
    business app by talking to a built-in assistant. Risky changes wait for your approval.
  </p>
  <h3>Is it free?</h3>
  <p>
    Yes, it is MIT licensed. The assistant runs on your own AI account, and that provider may charge
    you.
  </p>
  <h3>Where is my data?</h3>
  <p>
    In a local SQLite database on your computer. See <a href="/docs/data/">Your data</a>.
  </p>
  <h3>Does it send data anywhere?</h3>
  <p>
    Arthur sends no usage data or crash reports to HappyVertical. The assistant sends your prompts and the data it reads to your AI
    provider, under your own account. See the <a href="/privacy/">privacy policy</a>.
  </p>
  <h3>Does it work offline?</h3>
  <p>
    The app and your data are local. The assistant needs a network connection to reach your AI
    provider.
  </p>
  <h3>Is there a Windows version?</h3>
  <p>Not planned yet. Only macOS and Linux are planned so far.</p>
  <h3>How do I report a bug?</h3>
  <p>
    <a href="https://github.com/happyvertical/arthur/issues">Open an issue</a> on GitHub.
  </p>

  <h2>Known issues</h2>
  <ul>
    <li>There is no installer yet, and signing is not done.</li>
    <li>There are no screenshots yet.</li>
    <li>
      The platform Arthur depends on is blocked on the desktop smoke test,
      <a href="https://github.com/happyvertical/smrt/issues/5764">happyvertical/smrt#5764</a>.
    </li>
  </ul>

  <h2>Support</h2>
  <p>Support is best-effort, with no service level agreement.</p>
  <ul>
    <li><a href="https://github.com/happyvertical/arthur/issues">GitHub Issues</a></li>
    <li>GitHub Discussions, when enabled on the repository</li>
    <li><a href="https://github.com/happyvertical/arthur/blob/main/SUPPORT.md">SUPPORT.md</a></li>
    <li><a href="https://github.com/happyvertical/arthur/blob/main/SECURITY.md">SECURITY.md</a>, for security reports</li>
  </ul>

  <p><a href="/docs/data/">Your data: where it lives, export and delete</a></p>
</PageShell>
