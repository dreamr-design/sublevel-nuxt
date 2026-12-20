<script setup>
const site = useAppConfig();
const route = useRoute();
useHead({
  script: [
    site.chatsy_agent_id && { src: 'https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js', 'data-agent-id': site.chatsy_agent_id, 'data-button-background-color': '#ff5a3c', 'data-button-text-color': '#000000', tagPosition: 'bodyClose' },
    site.slapform_form_id && { src: 'https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js', defer: true, tagPosition: 'bodyClose' },
  ].filter(Boolean),
});
</script>

<template>
<div>
<a class="skip" href="#main">Skip to content</a>
  <header class="site-header">
    <div class="wrap header__inner">
      <a class="logo" href="/" aria-label="Sublevel Audio, home">
        <svg class="logo__mark" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10.5"/><path d="M12 1.5a10.5 10.5 0 0 1 0 21 6 10.5 0 0 0 0-21z"/></svg>
        <span>sublevel</span>
      </a>
      <button class="menu-btn" type="button" aria-controls="nav" aria-expanded="false"><span class="sr-only">Menu</span><span class="menu-btn__bars" aria-hidden="true"></span></button>
      <nav class="nav" id="nav" aria-label="Main">
        <ul>
          <li><a href="/" :aria-current="route.meta.slug === 'index' ? 'page' : null">Sounds</a></li>
          <li><a href="/#tools">DJ tools</a></li>
          <li><a href="/pricing/" :aria-current="route.meta.slug === 'pricing' ? 'page' : null">Pricing</a></li>
          <li><a href="/about/" :aria-current="route.meta.slug === 'about' ? 'page' : null">About</a></li>
          <li><a href="/blog/" :aria-current="route.meta.slug === 'blog' ? 'page' : null">Blog</a></li>
          <li><a href="/contact/" :aria-current="route.meta.slug === 'contact' ? 'page' : null">Contact</a></li>
          <li class="nav__cta"><a href="/pricing/" :aria-current="route.meta.slug === 'pricing' ? 'page' : null">Start with 100 free credits</a></li>
        </ul>
      </nav>
      <a class="btn btn--primary btn--small header__cta" href="/pricing/">Start free</a>
    </div>
  </header>
<slot />
<footer class="site-footer">
    <div class="wrap footer__grid">
      <div class="footer__blurb">
        <a class="logo" href="/" aria-label="Sublevel Audio, home">
          <svg class="logo__mark" viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10.5"/><path d="M12 1.5a10.5 10.5 0 0 1 0 21 6 10.5 0 0 0 0-21z"/></svg>
          <span>sublevel</span>
        </a>
        <p>A label and collective of club producers making royalty-free sample packs and DJ tools. Recorded in Rotterdam and Montréal, after dark.</p>
      </div>
      <div class="footer__col">
        <p class="footer__head">Sounds</p>
        <a href="/#packs">New packs</a>
        <a href="/#packs">Genres</a>
        <a href="/pricing/">Single packs</a>
      </div>
      <div class="footer__col">
        <p class="footer__head">Booth</p>
        <a href="/#tools">Camelot wheel</a>
        <a href="/#tools">Key finder</a>
        <a href="/#tools">Stem splitter</a>
      </div>
      <div class="footer__col">
        <p class="footer__head">Company</p>
        <a href="/about/">About</a>
        <a href="/pricing/">Pricing</a>
        <a href="/pricing/#faq">Licence</a>
        <a href="/blog/">Blog</a>
        <a href="/contact/">Contact</a>
      </div>
    </div>
    <div class="wrap footer__base">
      <p>© {{ new Date().getFullYear() }} Sublevel Audio B.V. All sounds royalty-free.</p>
      <p class="mono">Made after dark · 51.92° N</p>
    </div>
    <p class="theme-credit">Free theme by <a href="https://dreamr-design.github.io/dreamr-web" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
  </footer>



</div>
</template>
