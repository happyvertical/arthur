<script lang="ts">
  import type { Snippet } from 'svelte';

  let { children }: { children: Snippet } = $props();

  const repo = 'https://github.com/happyvertical/arthur';
</script>

<a class="skip" href="#main">Skip to content</a>

<header class="top">
  <div class="wrap bar">
    <a class="mark" href="/">Arthur</a>
    <nav aria-label="Site">
      <a href="/docs/">Docs</a>
      <a href={repo}>Source on GitHub</a>
    </nav>
  </div>
</header>

<main id="main" class="wrap page">
  {@render children()}
</main>

<footer class="foot">
  <div class="wrap">
    <nav aria-label="Legal and help">
      <a href="/docs/">Docs and help</a>
      <a href="/privacy/">Privacy</a>
      <a href="/terms/">Terms</a>
      <a href={`${repo}/blob/main/SUPPORT.md`}>Support</a>
      <a href={`${repo}/blob/main/SECURITY.md`}>Security</a>
    </nav>
    <p>Arthur by HappyVertical. This page has no trackers, analytics or sign-up form.</p>
  </div>
</footer>

<style>
  .wrap {
    width: min(100% - 2rem, 62rem);
    margin-inline: auto;
  }
  .skip {
    position: absolute;
    left: 1rem;
    top: -4rem;
    background: var(--ink);
    color: var(--bg);
    padding: 0.5rem 0.9rem;
    z-index: 10;
  }
  .skip:focus {
    top: 0.5rem;
  }
  .top {
    padding-block: 1rem;
    border-bottom: 1px solid var(--rule);
  }
  .bar {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 1rem;
    flex-wrap: wrap;
  }
  .bar nav {
    display: flex;
    gap: 1.25rem;
    flex-wrap: wrap;
  }
  .mark {
    font-family: var(--serif);
    font-size: 1.35rem;
    font-weight: 700;
    letter-spacing: 0.01em;
    color: var(--ink);
    text-decoration: none;
  }
  .page {
    padding-block: clamp(1.75rem, 4vw, 3rem);
  }
  .page :global(h1) {
    font-family: var(--serif);
    font-size: clamp(1.9rem, 5vw, 2.8rem);
    line-height: 1.12;
    margin: 0 0 1rem;
  }
  .page :global(h2) {
    font-family: var(--serif);
    font-size: clamp(1.3rem, 3.5vw, 1.7rem);
    margin: 2rem 0 0.75rem;
  }
  .page :global(p),
  .page :global(ul),
  .page :global(ol),
  .page :global(dl),
  .page :global(pre) {
    max-width: 42rem;
    margin: 0 0 1rem;
  }
  .page :global(pre) {
    overflow-x: auto;
    padding: 0.75rem 1rem;
    background: var(--paper);
    border: 1px solid var(--rule);
    font-family: var(--mono);
    font-size: 0.92rem;
  }
  .page :global(code) {
    font-family: var(--mono);
    font-size: 0.92em;
  }
  .page :global(.draft) {
    max-width: 42rem;
    padding: 0.6rem 0.9rem;
    margin: 0 0 1.5rem;
    background: var(--mark);
    color: var(--mark-ink);
    border-left: 4px solid var(--mark-edge);
  }
  .page :global(.draft a) {
    color: inherit;
  }
  .foot {
    padding-block: 2rem;
    color: var(--muted);
    font-size: 0.92rem;
    border-top: 1px solid var(--rule);
  }
  .foot nav {
    display: flex;
    gap: 1.25rem;
    flex-wrap: wrap;
    margin-bottom: 0.75rem;
  }
  .foot p {
    margin: 0;
  }
</style>
