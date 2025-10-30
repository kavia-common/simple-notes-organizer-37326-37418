<script lang="ts">
  import '../app.css';
  import '../theme.css';
  import Header from '$lib/components/Header.svelte';
  import Sidebar from '$lib/components/Sidebar.svelte';
  import { notesStore } from '$lib/stores/notes';
  import { browser } from '$app/environment';

  let { children } = $props();

  // Svelte 5 reactive state for counts
  let counts = $state({ all: 0, pinned: 0, trash: 0 });
  $effect(() => {
    const unsub = notesStore.subscribe((notes) => {
      counts.all = notes.filter(n => !n.deletedAt).length;
      counts.pinned = notes.filter(n => !n.deletedAt && n.pinned).length;
      counts.trash = notes.filter(n => !!n.deletedAt).length;
    });
    return () => unsub();
  });

  function newNote() {
    notesStore.create().then((n) => {
      if (!n) return;
      if (browser) location.assign(`/note/${n.id}`);
    });
  }

  function onSearch(q: string) {
    if (!browser) return;
    const url = new URL(location.href);
    if (q) url.searchParams.set('q', q); else url.searchParams.delete('q');
    history.replaceState({}, '', url);
  }

  $effect(() => {
    if (browser) notesStore.seedDemo();
  });

  function activeView(): 'all'|'pinned'|'trash' {
    if (!browser) return 'all';
    const url = new URL(location.href);
    if (location.pathname.startsWith('/trash')) return 'trash';
    if (url.searchParams.get('view') === 'pinned') return 'pinned';
    return 'all';
  }
</script>

<div class="app">
  <Header onNew={newNote} onSearch={onSearch} />
  <div class="content">
    <Sidebar active={activeView()} {counts} />
    <section class="main">
      {@render children()}
    </section>
  </div>
</div>

<style>
  .app {
    min-height: 100vh;
    background: var(--gradient);
  }
  .content {
    display: grid;
    grid-template-columns: 260px 1fr;
    gap: 16px;
    padding: 16px;
  }
  .main {
    min-height: calc(100vh - 100px);
  }

  @media (max-width: 900px) {
    .content { grid-template-columns: 1fr; }
    :global(.sidebar) { position: relative; top: 0; height: auto; width: 100%; }
  }
</style>
