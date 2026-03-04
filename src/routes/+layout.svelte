<script>
  import './layout.css';
  import favicon from '$lib/assets/favicon.svg';

  let { children } = $props();

  let menuOpen = $state(false);

  function closeMenu() {
    menuOpen = false;
  }
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<div class="min-h-screen bg-sky-200">
  <header class="sticky top-0 z-50 border-b bg-white/80 backdrop-blur">
    <nav class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3">
      <!-- Logo -->
      <a href="/" class="flex items-center gap-2 font-semibold text-slate-900">
        <div class="h-9 w-9 rounded-xl bg-blue-600"></div>
        <span>Sentri</span> 
      </a>

      <!-- Desktop links -->
      <div class="hidden items-center gap-8 md:flex">
        <a href="#home" class="text-slate-700 hover:text-slate-900">Home</a>
        <a href="#about" class="text-slate-700 hover:text-slate-900">About</a>
        <a href="#contact" class="text-slate-700 hover:text-slate-900">Contact</a>
      </div>

      <!-- Mobile button -->
      <button
        class="inline-flex items-center justify-center rounded-lg p-2 text-slate-700 hover:bg-slate-100 md:hidden"
        aria-label="Toggle menu"
        aria-expanded={menuOpen}
        on:click={() => (menuOpen = !menuOpen)}
      >
        {#if !menuOpen}
          <!-- hamburger -->
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        {:else}
          <!-- X -->
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        {/if}
      </button>
    </nav>

    <!-- Mobile dropdown -->
    {#if menuOpen}
      <div class="border-t bg-white md:hidden">
        <div class="mx-auto flex max-w-6xl flex-col px-4 py-3">
          <a href="#home" class="rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100" on:click={closeMenu}>Home</a>
          <a href="#about" class="rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100" on:click={closeMenu}>About</a>
          <a href="#contact" class="rounded-lg px-3 py-2 text-slate-700 hover:bg-slate-100" on:click={closeMenu}>Contact</a>
        </div>
      </div>
    {/if}
  </header>

  <!-- Page content -->
  <main id="home" class="mx-auto max-w-6xl px-4 py-10">
    {@render children()}
  </main>
</div>