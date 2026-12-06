<script lang="ts">
  import { page } from '$app/state';
  import PageShell from '../lib/PageShell.svelte';
  import Seo from '../lib/Seo.svelte';
</script>

<Seo
  title="Page not found - Arthur"
  description="That page does not exist. Arthur is an open source desktop app, in development."
  path="/404/"
/>

<PageShell>
  {#if page.status === 404}
    <h1>Page not found</h1>
    <p>There is no page at this address. The links below are the pages that exist.</p>
  {:else}
    <h1>Something went wrong</h1>
    <p>This page could not be shown. Try again in a moment.</p>
  {/if}
  <ul>
    <li><a href="/">Arthur home page</a></li>
    <li><a href="/docs/">Docs and help</a></li>
    <li><a href="https://github.com/happyvertical/arthur/issues">Report a problem on GitHub</a></li>
  </ul>
</PageShell>
