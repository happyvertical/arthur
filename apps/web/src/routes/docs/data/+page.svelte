<script lang="ts">
  import PageShell from '../../../lib/PageShell.svelte';
  import Seo from '../../../lib/Seo.svelte';
</script>

<Seo
  title="Your data - Arthur docs"
  description="Where Arthur keeps your data, and how to back it up, export it and delete it."
  path="/docs/data/"
/>

<PageShell>
  <h1>Your data: where it lives, export and delete</h1>

  <h2>Where it lives</h2>
  <p>
    Arthur keeps your data in a local SQLite database, in a dedicated folder named after the app inside
    your operating system's data directory. By the underlying framework's defaults that base is:
  </p>
  <ul>
    <li>macOS: <code>~/Library/Application Support/</code></li>
    <li>Linux: <code>$XDG_DATA_HOME</code>, or <code>~/.local/share/</code> if unset</li>
  </ul>
  <p>
    The folder holds <code>application.sqlite</code> (the database), plus <code>assets/</code> and
    <code>secrets/</code>. We have not verified the exact folder name for a packaged app, because
    there is no release yet, so check the base directory above for a folder that contains
    <code>application.sqlite</code>.
  </p>
  <p>
    To choose the location yourself, set <code>SMRT_DATA_DIR</code> in <code>apps/app/.env</code>
    to a private directory outside the checkout.
  </p>

  <h2>Back up</h2>
  <p>
    Quit Arthur, then copy the whole data folder. Copy the folder, not only the database file, so the
    assets and secrets stay with it.
  </p>

  <h2>Export</h2>
  <p>
    There is no export feature yet. Today, your export is the data folder above: the database is a
    standard SQLite file you can open with any SQLite tool.
  </p>

  <h2>Delete</h2>
  <ol>
    <li>Quit Arthur.</li>
    <li>Delete the data folder.</li>
    <li>Remove <code>ANTHROPIC_API_KEY</code> from <code>apps/app/.env</code>, if you set it there.</li>
    <li>Revoke the key in your AI provider's console.</li>
  </ol>

  <h2>What your AI provider keeps</h2>
  <p>
    The assistant sends your prompts and the data it reads to your AI provider, under your own account.
    What they keep, and for how long, is set by their policy, not ours. Check their terms, and delete
    history there if they offer it.
  </p>
</PageShell>
