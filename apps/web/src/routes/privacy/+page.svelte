<script lang="ts">
  import PageShell from '../../lib/PageShell.svelte';
  import Seo from '../../lib/Seo.svelte';
</script>

<Seo
  title="Privacy policy (draft) - Arthur"
  description="What data the Arthur website and the Arthur desktop app collect. Short answer: none by us."
  path="/privacy/"
/>

<PageShell>
  <h1>Privacy policy</h1>
  <p class="draft">Draft, not yet reviewed by a lawyer. Pending legal sign-off by the owner before it is relied on.</p>

  <h2>Summary</h2>
  <p>
    Arthur is not released yet. The website collects nothing about you, and the app keeps your data on
    your own computer. Arthur's built-in assistant sends what it works on to the AI provider whose
    account you connect.
  </p>

  <h2>This website</h2>
  <ul>
    <li>No cookies, no trackers, no analytics, no third-party scripts and no sign-up form.</li>
    <li>
      The site is served from AWS (S3 and CloudFront). Like any web host, they keep standard access
      logs (such as IP address, requested page and time). HappyVertical does not use these logs to
      identify visitors.
    </li>
  </ul>

  <h2>The Arthur app</h2>
  <ul>
    <li>
      Your data lives in a local SQLite database in your operating system's data directory. It is not
      uploaded to HappyVertical. See <a href="/docs/data/">Your data</a>.
    </li>
    <li>
      <strong>AI processing disclosure.</strong> The built-in assistant runs on your own AI account
      (for example an Anthropic API key). When you use it, your prompts, and the data the assistant
      reads to answer them, are sent to that AI provider under your account. The provider's own terms
      and privacy policy govern what they do with it. HappyVertical does not receive it.
    </li>
    <li>
      Arthur sends no analytics, usage data or crash reports to HappyVertical today. If analytics or crash reporting is
      ever added, it will be opt-in and off by default.
    </li>
  </ul>

  <h2>Deleting and exporting your data</h2>
  <p>
    Your data is on your machine, so you control it. See <a href="/docs/data/">Your data</a> for how to
    back up, export and delete it.
  </p>

  <h2>Contact</h2>
  <p>
    Open an issue on <a href="https://github.com/happyvertical/arthur/issues">GitHub</a>. A privacy
    mailbox is not live yet.
  </p>
</PageShell>
