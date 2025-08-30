<script>
  import "../app.css";
  const links = [
    { href: "/", label: "Home" },
    { href: "/resume", label: "Resume" },
  ];
</script>

<div class="container">

  <main class="py-4">
    <slot />
  </main>

  <footer class="py-12 text-center text-sm opacity-70">
    Built with TypeScript · SvelteKit · Tailwind CSS · Vite · Deployed on Vercel
  </footer>
</div>
