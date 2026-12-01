<script>
  import { onMount } from "svelte";
  import { Button } from "m3-svelte";
  import {
    ArrowUpRight,
    BookOpen,
    Braces,
    CalendarDays,
    Database,
    Globe,
    Layers,
    Moon,
    Puzzle,
    Server,
    ShieldCheck,
    Sun,
    Workflow,
  } from "kubai-icons-svelte";

  let isDark = $state(true);

  function applyTheme(dark) {
    isDark = dark;
    document.documentElement.dataset.theme = dark ? "dark" : "light";
    localStorage.setItem("najova-theme", dark ? "dark" : "light");
  }

  function toggleTheme() {
    applyTheme(!isDark);
  }

  onMount(() => {
    const saved = localStorage.getItem("najova-theme");
    const prefersDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
    applyTheme(saved ? saved === "dark" : prefersDark);
  });

  const navigation = [
    { label: "Language", href: "#language", icon: Braces },
    { label: "The stack", href: "#stack", icon: Layers },
    { label: "Extensions", href: "#extensions", icon: Puzzle },
    { label: "Najoutines", href: "#najoutines", icon: Workflow },
    { label: "Roadmap", href: "#roadmap", icon: CalendarDays },
  ];

  const stackLayers = [
    { name: "Sandboxing", detail: "A contained execution surface", icon: ShieldCheck },
    { name: "Frontend", detail: "The user-facing layer", icon: Globe },
    { name: "Backend", detail: "Application logic and services", icon: Workflow },
    { name: "Database", detail: "Persistent application data", icon: Database },
    { name: "Web server", detail: "The layer that serves it", icon: Server },
  ];
</script>

<svelte:head>
  <meta name="color-scheme" content="light dark" />
</svelte:head>

<header class="site-header">
  <a class="wordmark" href="#top" aria-label="Najova home">
    <span class="wordmark-mark">N</span>
    <span>najova</span>
  </a>

  <nav class="desktop-nav" aria-label="Page navigation">
    {#each navigation as item}
      <a href={item.href}>
        <svelte:component this={item.icon} size={17} />
        <span>{item.label}</span>
      </a>
    {/each}
  </nav>

  <div class="header-actions">
    <button class="theme-toggle" type="button" onclick={toggleTheme} aria-label={isDark ? "Switch to light theme" : "Switch to dark theme"} title={isDark ? "Switch to light theme" : "Switch to dark theme"}>
      {#if isDark}
        <Sun size={19} />
      {:else}
        <Moon size={19} />
      {/if}
    </button>
    <a class="header-docs" href="https://docs.najova.com/" target="_blank" rel="noreferrer">
      <span>Docs</span>
      <ArrowUpRight size={16} />
    </a>
  </div>
</header>

<main id="top">
  <section class="hero section-shell">
    <div class="hero-copy">
      <div class="eyebrow"><span class="status-dot"></span> A unified stack language</div>
      <h1>One language.<br /><span>Room for the whole stack.</span></h1>
      <p class="hero-lede">Najova brings the pieces of an application closer together, with a script-style language designed to feel direct, readable and adaptable.</p>
      <div class="hero-actions">
        <Button variant="filled" onclick={() => window.open("https://docs.najova.com/", "_blank", "noopener,noreferrer")}>
          Explore the documentation
          <ArrowUpRight size={18} />
        </Button>
        <a class="text-action" href="#language">Get to know the language <span>↓</span></a>
      </div>
      <div class="hero-footnote"><span class="footnote-rule"></span> Designed to fit into a stack, or become one.</div>
    </div>

    <div class="hero-visual" aria-label="Conceptual illustration of a unified application stack">
      <div class="visual-orbit orbit-one"></div>
      <div class="visual-orbit orbit-two"></div>
      <div class="visual-core">
        <div class="core-symbol">N<span>.</span></div>
        <span>NAJOVA</span>
      </div>
      <div class="orbit-label label-top"><span class="orbit-dot"></span> Language</div>
      <div class="orbit-label label-right"><span class="orbit-dot"></span> Runtime</div>
      <div class="orbit-label label-bottom"><span class="orbit-dot"></span> Extensions</div>
      <div class="orbit-label label-left"><span class="orbit-dot"></span> Stack</div>
      <div class="visual-caption">A connected way to build.</div>
    </div>
  </section>

  <div class="marquee-strip" aria-label="Najova design principles">
    <span>READABLE BY DESIGN</span><i></i><span>STACK-LEVEL FLEXIBILITY</span><i></i><span>EXTENSIBLE AT ITS CORE</span><i></i><span>CONCURRENCY BUILT IN</span>
  </div>

  <section id="language" class="content-section section-shell">
    <div class="section-intro">
      <span class="section-index">01 / THE LANGUAGE</span>
      <h2>A scripting feel.<br /><em>More room to build.</em></h2>
    </div>
    <div class="language-content">
      <p class="section-lede">Najova takes cues from script-style languages such as BDFD and Forge Script, then places readability and a more approachable developer experience at the centre.</p>
      <div class="language-points">
        <article>
          <span class="point-number">01</span>
          <div><h3>Familiar rhythm</h3><p>A script-first approach keeps the experience direct and approachable.</p></div>
        </article>
        <article>
          <span class="point-number">02</span>
          <div><h3>One language to learn</h3><p>A unified language aims to reduce the distance between the different layers of an application.</p></div>
        </article>
        <article>
          <span class="point-number">03</span>
          <div><h3>Made to adapt</h3><p>Extensions can shape the language and its ecosystem around different needs.</p></div>
        </article>
      </div>
      <a class="inline-link" href="https://docs.najova.com/" target="_blank" rel="noreferrer">Read the official language reference <ArrowUpRight size={16} /></a>
    </div>
  </section>

  <section id="stack" class="stack-section">
    <div class="section-shell">
      <div class="section-intro stack-intro">
        <span class="section-index">02 / A UNIFIED STACK</span>
        <h2>Use one piece.<br /><em>Or connect the whole.</em></h2>
        <p>Najova is designed to slot into an existing technology stack or operate as a complete stack on its own. Its owner describes a scope that spans the layers below.</p>
      </div>

      <div class="stack-layout">
        <div class="stack-list">
          {#each stackLayers as layer, i}
            <article class="stack-row">
              <span class="stack-count">0{i + 1}</span>
              <svelte:component this={layer.icon} size={22} />
              <div class="stack-row-copy"><h3>{layer.name}</h3><p>{layer.detail}</p></div>
              <span class="stack-row-line"></span>
            </article>
          {/each}
        </div>
        <div class="stack-note">
          <div class="stack-note-top"><Layers size={20} /><span>ONE CONNECTED SURFACE</span></div>
          <div class="stack-note-visual">
            <div class="stack-bar bar-one">Frontend</div>
            <div class="stack-bar bar-two">Backend</div>
            <div class="stack-bar bar-three">Database</div>
            <div class="stack-bar bar-four">Web server</div>
          </div>
          <p>These capabilities are presented as the project's intended full-stack scope, not as a claim that every layer is production-ready today.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="extensions" class="content-section section-shell extension-section">
    <div class="section-intro">
      <span class="section-index">03 / EXTENSIBILITY</span>
      <h2>A language that<br /><em>can change with you.</em></h2>
    </div>
    <div class="extension-content">
      <p class="section-lede">Extensions and extension packages are part of Najova's design for customisation. They give developers a way to change and extend how the language behaves, rather than treating the language as a fixed surface.</p>
      <div class="extension-card">
        <div class="extension-card-head">
          <div class="extension-icon"><Puzzle size={23} /></div>
          <div><span class="mini-label">EXTENSION MODEL</span><h3>Build beyond the defaults.</h3></div>
        </div>
        <div class="extension-flow">
          <div class="flow-node"><span>01</span><strong>Core language</strong></div>
          <div class="flow-connector"></div>
          <div class="flow-node flow-highlight"><span>02</span><strong>Extension packages</strong></div>
          <div class="flow-connector"></div>
          <div class="flow-node"><span>03</span><strong>Your environment</strong></div>
        </div>
        <p>The ecosystem's stated ambition is to give developers more control over package behaviour and customisation than a conventional install-and-import workflow.</p>
      </div>
    </div>
  </section>

  <section id="najoutines" class="concurrency-section">
    <div class="section-shell concurrency-grid">
      <div class="concurrency-copy">
        <span class="section-index">04 / CONCURRENCY</span>
        <h2>Meet <em>Najoutines.</em></h2>
        <p class="section-lede">Najoutines are Najova's concurrency primitives, designed to make concurrent work a first-class part of the language.</p>
        <p class="concurrency-detail">The project owner reports that their performance is intended to sit close to Go Goroutines, with some observed cases slightly faster. This is an owner-reported observation, not an independently verified benchmark.</p>
        <a class="inline-link" href="https://docs.najova.com/" target="_blank" rel="noreferrer">Explore the concurrency docs <ArrowUpRight size={16} /></a>
      </div>
      <div class="concurrency-visual">
        <div class="concurrency-heading"><Workflow size={19} /><span>CONCURRENT WORK</span><span class="live-pill">PARALLEL</span></div>
        <div class="thread-origin">Najova runtime</div>
        <div class="thread-stem"></div>
        <div class="thread-branches">
          <div class="thread-branch"><span class="thread-node"></span><span class="thread-label">Task A</span><div class="thread-track"><i></i></div></div>
          <div class="thread-branch"><span class="thread-node"></span><span class="thread-label">Task B</span><div class="thread-track"><i></i></div></div>
          <div class="thread-branch"><span class="thread-node"></span><span class="thread-label">Task C</span><div class="thread-track"><i></i></div></div>
        </div>
        <div class="thread-result"><span></span> Work progresses concurrently</div>
      </div>
    </div>
  </section>

  <section id="roadmap" class="content-section section-shell roadmap-section">
    <div class="section-intro">
      <span class="section-index">05 / WHAT'S AHEAD</span>
      <h2>Built in steps.<br /><em>Released with care.</em></h2>
    </div>
    <div class="roadmap-content">
      <p class="section-lede">The following timeline reflects current development targets shared by the project owner. Dates are plans, not guaranteed release commitments.</p>
      <div class="timeline">
        <article class="timeline-item timeline-current">
          <div class="timeline-marker"></div>
          <div class="timeline-meta"><span>UP NEXT</span><time>Before 2027</time></div>
          <h3>v1.0.0-rc.1</h3>
          <p>First release candidate targeted before New Year's 2027.</p>
        </article>
        <article class="timeline-item">
          <div class="timeline-marker"></div>
          <div class="timeline-meta"><span>ITERATION</span><time>Approximately every 2 weeks</time></div>
          <h3>Subsequent releases</h3>
          <p>Follow-up versions are planned on an approximately fortnightly cadence.</p>
        </article>
        <article class="timeline-item">
          <div class="timeline-marker"></div>
          <div class="timeline-meta"><span>TENTATIVE TARGET</span><time>Mid-2027</time></div>
          <h3>Full release</h3>
          <p>A full release is tentatively targeted for around mid-2027, following testing.</p>
        </article>
      </div>
    </div>
  </section>

  <section class="closing-section section-shell">
    <div class="closing-mark">N<span>.</span></div>
    <div class="closing-copy">
      <span class="section-index">THE NEXT STEP IS YOURS</span>
      <h2>Explore what<br />Najova can become.</h2>
      <p>Start with the official documentation and follow the language as it takes shape.</p>
    </div>
    <Button variant="filled" onclick={() => window.open("https://docs.najova.com/", "_blank", "noopener,noreferrer")}>
      Open Najova docs
      <ArrowUpRight size={18} />
    </Button>
  </section>
</main>

<footer class="site-footer section-shell">
  <a class="wordmark footer-wordmark" href="#top"><span class="wordmark-mark">N</span><span>najova</span></a>
  <span>One language. A whole stack.</span>
  <a href="https://docs.najova.com/" target="_blank" rel="noreferrer">Official documentation <ArrowUpRight size={14} /></a>
</footer>
