<script lang="ts">
  type Exp = { period: string; title: string; company: string; url: string };
  const experiences: Exp[] = [
    { period: "Sep 2020 — May 2021", title: "Cornell University", company: "Master in Information Science", url: "#" },
  ];

  const skills: Record<string, { label: string; cls: string }[]> = {
    Languages: [
      { label: "TypeScript",  cls: "bg-cyan-300" },
      { label: "Node.js",     cls: "bg-emerald-300" },
    ],
    Frontend: [
      { label: "Svelte",      cls: "bg-lime-300" },
      { label: "React",       cls: "bg-sky-300" },
    ],

  };
</script>

<section class="stack">
  <!-- Hero -->
  <header class="space-y-3">
    <h1>Yidan Xu</h1>
    <p class="text-2xl font-semibold" style="font-family: var(--serif);">Modern Staff Software Engineer</p>
    <p>
      Hey, I'm <a href="#">Yidan Xu</a>. I love learning new technologies and how things made.
    </p>
  </header>

  <!-- Experience -->
  <section id="experience" class="sec mt-16">
    <h2>Experience</h2>
    <div class="heading-accent">
      <span class="seg seg-primary w-40"></span>
      <span class="seg seg-primary w-36"></span>
      <span class="seg seg-secondary w-32"></span>
      <span class="seg seg-secondary w-28"></span>
    </div>

    <p class="mt-4">
      If you'd like, you can view a <a class="font-semibold" href="/resume">full version of résumé</a> available here.
    </p>

    <ul class="mt-6 space-y-6">
      {#each experiences as e}
        <li class="exp-row">
          <div class="muted text-sm">{e.period}</div>
          <div>
            <div class="font-semibold">{e.title}</div>
            <div class="text-sm"><a class="underline" href={e.url} target="_blank" rel="noreferrer">{e.company}</a></div>
          </div>
        </li>
      {/each}
    </ul>
  </section>

  <!-- Skills -->
  <section id="skills" class="sec mt-16">
    <h2>Skills</h2>
    <p class="muted">I've collected a small gathering of knowledge from things I've worked on, too.</p>

    <ul class="mt-6 space-y-4">
      {#each Object.entries(skills) as [category, items]}
        <li class="skills-row">
          <div class="font-semibold">{category}</div>
          <div class="chips">
            {#each items as it}
              <span class={"chip " + it.cls}>{it.label}</span>
            {/each}
          </div>
        </li>
      {/each}
    </ul>
  </section>


  <!-- ======================= Projects ======================= -->
<section id="projects" class="sec mt-16">
  <h2>Projects</h2>
  <div class="heading-accent">
    <span class="seg seg-primary w-40"></span>
    <span class="seg seg-primary w-36"></span>
    <span class="seg seg-secondary w-32"></span>
    <span class="seg seg-secondary w-28"></span>
  </div>

  <ul class="mt-6 space-y-6">
    <li class="project-item">
      <h3 class="font-semibold">placeholder</h3>
      <p>Placeholder</p>
      <a class="underline" href="#" target="_blank" rel="noreferrer">Reference</a>
    </li>

  </ul>
</section>

<!-- ======================= Contact ======================== -->
<section id="contact" class="sec mt-16">
  <h2>Contact</h2>
  <div class="heading-accent">
    <span class="seg seg-primary w-40"></span>
    <span class="seg seg-primary w-36"></span>
    <span class="seg seg-secondary w-32"></span>
    <span class="seg seg-secondary w-28"></span>
  </div>

  <ul class="mt-6 space-y-4">
    <li class="contact-row">
      <span class="contact-pill pill-gh">GH</span>
      <a class="underline" href="https://github.com/yourhandle" target="_blank" rel="noreferrer">@yourhandle</a>
    </li>
    <li class="contact-row">
      <span class="contact-pill pill-dev">DEV</span>
      <a class="underline" href="https://dev.to/yourhandle" target="_blank" rel="noreferrer">@yourhandle</a>
    </li>
    <li class="contact-row">
      <span class="contact-pill pill-in">in</span>
      <a class="underline" href="https://www.linkedin.com/in/yourhandle" target="_blank" rel="noreferrer">@yourhandle</a>
    </li>
  </ul>
</section>

</section>
