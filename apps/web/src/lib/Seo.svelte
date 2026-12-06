<script lang="ts">
  // Title, description, canonical link and share-card tags for one page.
  const origin = 'https://arthur.happyvertical.com';

  let {
    title,
    description,
    path = '/',
  }: { title: string; description: string; path?: string } = $props();

  const url = $derived(`${origin}${path}`);
  const image = `${origin}/og.png`;
</script>

<svelte:head>
  <title>{title}</title>
  <meta name="description" content={description} />
  <link rel="canonical" href={url} />
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Arthur" />
  <meta property="og:title" content={title} />
  <meta property="og:description" content={description} />
  <meta property="og:url" content={url} />
  <meta property="og:image" content={image} />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta property="og:image:alt" content="Arthur: an app that builds itself from the smrt toolkit." />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content={title} />
  <meta name="twitter:description" content={description} />
  <meta name="twitter:image" content={image} />
</svelte:head>
