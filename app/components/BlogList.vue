<script setup>
import { blogPage } from '~/utils/posts';

const props = defineProps({ number: { type: Number, required: true } });
const list = blogPage(props.number);
if (!list) throw createError({ statusCode: 404, statusMessage: 'Not found', fatal: true });
useHead({
  title: 'Blog · Sublevel Audio',
  meta: [
    { name: 'description', content: 'Notes from the booth: how our producers build sample packs, prep DJ sets, mix in key and clear samples for release, written by the people who make the sounds.' },
  ],
});
</script>

<template>
<main id="main">
    <section class="page-head">
      <div class="glow" aria-hidden="true"></div>
      <div class="wrap">
        <p class="kicker"><span class="dot" aria-hidden="true"></span>The blog</p>
        <h1>Notes from the booth. <span class="muted">Written after the set.</span></h1>
        <p class="lead">How our producers build packs, prep sets and clear samples for release, written by the people whose names are on the sounds.</p>
      </div>
    </section>

    <section class="section section--flush" aria-labelledby="posts-title">
      <div class="wrap">
        <h2 class="sr-only" id="posts-title">Latest posts</h2>
        <div class="posts">
          <template v-for="entry in list.posts" :key="entry.url">
            <article class="post-card reveal">
              <div class="cover"><img :src="entry.cover" :alt="entry.alt" width="800" height="600" loading="lazy"></div>
              <div class="post-card__body">
                <p class="post-card__tag">Booth notes</p>
                <h2 class="post-card__title"><a :href="entry.url">{{ entry.title }}</a></h2>
                <p class="post-card__excerpt">{{ entry.description }}</p>
                <p class="post-card__meta"><span>Sublevel Audio</span><span class="post-card__date">{{ entry.date }}</span></p>
              </div>
            </article>
          </template>
        </div>

        <nav class="pagination" aria-label="Blog pages">
          <template v-if="list.prev"><a class="pagination__step" :href="list.prev">← Newer</a></template>
          <template v-if="list.next"><a class="pagination__step pagination__step--older" :href="list.next">Older →</a></template>
        </nav>
      </div>
    </section>
  </main>
</template>
