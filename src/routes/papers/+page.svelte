<script>
  import Block from "$lib/components/Block.svelte";
  import papers from "$lib/data/papers.json";
</script>

<svelte:head>
  <title>Accepted Papers — NeurIPS 2026 Second Workshop on ML×OR</title>
  <meta
    name="description"
    content="Accepted papers for the NeurIPS 2026 Second Workshop on ML×OR."
  />
</svelte:head>

<main class="pt-8 md:pt-16">
  <Block>
    <a
      href="/"
      class="font-mono text-sm text-gray-600 underline underline-offset-4 hover:text-black"
    >
      ← Workshop home
    </a>
    <div class="mt-8 mb-4 font-mono text-sm text-gray-500">
      NeurIPS 2026 · Second Workshop on ML×OR
    </div>
    <h1 id="papers" class="mb-6 text-2xl font-bold">Accepted Papers</h1>

    <div class="space-y-6">
      {#each papers as paper (paper.title)}
        <article
          class="rounded-xl border border-gray-200 p-6 transition hover:border-blue-500/10 hover:shadow-blue-500/10"
        >
          <h2 class="text-lg font-semibold text-gray-800">
            {#if paper.url}
              <a
                href={paper.url}
                target="_blank"
                rel="noreferrer"
                class="hover:underline"
              >
                {paper.title}
              </a>
            {:else}
              {paper.title}
            {/if}
          </h2>
          <p class="mt-2 mb-0 text-sm text-gray-600">
            {paper.authors.join(", ")}
          </p>
        </article>
      {/each}
    </div>
    <a
      href="#papers"
      class="mt-8 inline-block font-mono text-sm text-gray-600 underline underline-offset-4 hover:text-black"
    >
      Back to top ↑
    </a>
  </Block>
</main>
