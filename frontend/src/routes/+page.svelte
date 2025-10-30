<script lang="ts">
  import { notesStore, searchNotes, type Note } from '$lib/stores/notes';
  import TagFilter from '$lib/components/TagFilter.svelte';
  import NoteList from '$lib/components/NoteList.svelte';
  import NoteEditor from '$lib/components/NoteEditor.svelte';

  import { goto } from '$app/navigation';
  import { browser } from '$app/environment';



  let allNotes = $state<Note[]>([]);
  let filtered = $state<Note[]>([]);
  let selectedTags = $state<string[]>([]);
  let query = $state('');
  let current = $state<Note | null>(null);

  $effect(() => {
    const unsub = notesStore.subscribe((ns) => {
      allNotes = ns.filter(n => !n.deletedAt);
      // Keep current note in sync
      if (current) current = ns.find(n => n.id === current?.id) || null;
      applyFilter();
    });
    return () => unsub();
  });

  $effect(() => {
    if (!browser) return;
    const url = new URL(location.href);
    const q = url.searchParams.get('q') || '';
    const view = url.searchParams.get('view') || '';
    query = q;
    applyFilter();
    if (view === 'pinned') filtered = filtered.filter(n => n.pinned);
  });

  function applyFilter() {
    const safeNotes = Array.isArray(allNotes) ? allNotes : [];
    const safeTags = Array.isArray(selectedTags) ? selectedTags : [];
    filtered = searchNotes(safeNotes, query || '', safeTags).sort((a,b) => {
      if (a.pinned !== b.pinned) return a.pinned ? -1 : 1;
      return b.updatedAt - a.updatedAt;
    });
  }

  function selectNote(id: string) {
    goto(`/note/${id}`);
    current = allNotes.find(n => n.id === id) || null;
  }

  function toggleTag(tag: string) {
    if (selectedTags.includes(tag)) selectedTags = selectedTags.filter(t => t !== tag);
    else selectedTags = [...selectedTags, tag];
    applyFilter();
  }
</script>

<svelte:head><title>Notes</title></svelte:head>

<div class="page grid">
  <div class="left">
    <div class="filters ocean-surface">
      <TagFilter available={allTags} selected={selectedTags} onToggle={toggleTag} />
    </div>
    <NoteList notes={filtered} onSelect={selectNote} />
  </div>
  <div class="right">
    <NoteEditor note={current} onSave={(patch) => current && notesStore.update(current.id, patch)} onDelete={() => current && notesStore.softDelete(current.id)} onTogglePin={() => current && notesStore.togglePin(current.id)} />
  </div>
</div>

<style>
  .grid {
    grid-template-columns: 380px 1fr;
  }
  .left { display: grid; gap: 12px; }
  .filters { padding: 10px; }
  .right { min-height: 400px; }
  @media (max-width: 1100px) {
    .grid { grid-template-columns: 1fr; }
  }
</style>
