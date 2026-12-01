<script>
  import { onMount } from "svelte";

  let isDark = $state(false);

  function setTheme(dark) {
    isDark = dark;
    document.documentElement.dataset.theme = dark ? "dark" : "light";
    localStorage.setItem("najova-theme", dark ? "dark" : "light");
  }

  onMount(() => {
    const saved = localStorage.getItem("najova-theme");
    setTheme(saved ? saved === "dark" : window.matchMedia("(prefers-color-scheme: dark)").matches);
  });

  function toggleTheme() {
    setTheme(!isDark);
  }
</script>

<svelte:head>
  <title>Najova</title>
  <meta name="description" content="An introduction to Najova, a script-style language with a unified-stack vision." />
  <meta name="color-scheme" content="light dark" />
</svelte:head>

<header class="site-header">
  <a class="wordmark" href="#top">najova<span>.</span></a>
  <nav aria-label="Main navigation">
    <a href="#about">About</a>
    <a href="#features">Features</a>
    <a href="#roadmap">Roadmap</a>
  </nav>
  <div class="header-actions">
    <button class="theme-toggle" type="button" onclick={toggleTheme} aria-label={isDark ? "Switch to light theme" : "Switch to dark theme"}>
      {isDark ? "☼" : "☾"}
    </button>
    <a class="docs-link" href="https://docs.najova.com/" target="_blank" rel="noreferrer">Documentation ↗</a>
  </div>
</header>

<main id="top" class="article">
  <div class="article-meta">
    <span>INTRODUCING NAJOVA</span>
    <span class="meta-dot">·</span>
    <span>A LANGUAGE IN DEVELOPMENT</span>
  </div>

  <h1>One language.<br />A whole stack.</h1>
  <p class="intro">Najova is a script-style language exploring a simpler way to build software across the stack. Write in one place, extend what you need, and shape the tools around your project.</p>

  <div class="article-rule"></div>

  <section id="about">
    <h2>A familiar way to write</h2>
    <p>Inspired by the approachable style of languages such as BDFD and Forge Script, Najova puts readability first. The goal is a language that feels natural to work with while reaching beyond the boundaries of a traditional scripting environment.</p>
  </section>

  <section id="features">
    <h2>One language, more possibilities</h2>
    <p>Najova is designed to work alongside an existing stack or to become the stack itself. Its intended scope includes sandboxing, frontend and backend development, databases, and web serving.</p>
    <p>Extensions and packages are part of that idea. They let developers customise and expand the language, with an ecosystem intended to offer more control over how packages behave.</p>
  </section>

  <section>
    <h2>Concurrency with Najoutines</h2>
    <p>Najoutines are Najova's concurrency primitives. They are intended to make concurrent work a natural part of the language rather than something bolted on afterwards.</p>
    <p class="note">The project owner reports performance close to Go Goroutines, with some observed cases slightly faster. These are early, owner-reported observations, not independently verified benchmarks.</p>
  </section>

  <section id="roadmap">
    <h2>What's next</h2>
    <p>The current target is <strong>v1.0.0-rc.1 before New Year's 2027</strong>, followed by releases roughly every two weeks. A full release is tentatively planned for mid-2027, after further testing.</p>
    <p class="note">These dates are development targets and may change.</p>
  </section>

  <div class="article-footer">
    <p>Najova is a work in progress.</p>
    <a href="https://docs.najova.com/" target="_blank" rel="noreferrer">Read the documentation ↗</a>
  </div>
</main>

<footer class="site-footer">
  <a class="wordmark" href="#top">najova<span>.</span></a>
  <span>Made to grow.</span>
</footer>
