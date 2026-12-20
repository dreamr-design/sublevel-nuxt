<script setup>
import { blogEntry } from '~/utils/posts';

definePageMeta({ slug: 'blog-post' });
const entry = blogEntry(useRoute().params.slug);
if (!entry) throw createError({ statusCode: 404, statusMessage: 'Not found', fatal: true });
useHead({
  title: entry.title,
  meta: [
    { name: 'description', content: entry.description },
  ],
});
</script>

<template>
<main id="main">
    <article class="post">
      <header class="page-head post-head">
        <div class="glow" aria-hidden="true"></div>
        <div class="wrap">
          <p class="kicker"><span class="dot" aria-hidden="true"></span>Booth notes</p>
          <h1>{{ entry.title }}</h1>
          <p class="lead">{{ entry.description }}</p>
          <p class="post-meta"><span>Sublevel Audio</span><span>{{ entry.date }}</span></p>
        </div>
      </header>

      <div class="wrap post-lead">
        <img :src="entry.cover" :alt="entry.alt" width="800" height="600">
      </div>

      <div class="wrap">
        <div class="post-body" v-html="entry.content"></div>
        <a class="link-arrow post-back" href="/blog/">← Back to the blog</a>
      </div>
    </article>
  </main>
</template>
