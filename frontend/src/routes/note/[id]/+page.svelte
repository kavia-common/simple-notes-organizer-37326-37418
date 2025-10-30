<script lang="ts">
  import { page } from '$app/stores';
  import { notesStore, type Note } from '$lib/stores/notes';
  import NoteEditor from '$lib/components/NoteEditor.svelte';

  let note = $state<Note | null>(null);

  $effect(() => {
    const stop = notesStore.subscribe((ns) => {
      const id = $page.params.id;
      note = ns.find(n => n.id === id) || null;
    });
    return () => stop();
  });
</script>

<div class="container">
  <NoteEditor
    note={note}
    onSave={(patch) => note && notesStore.update(note.id, patch)}
    onDelete={() => note && notesStore.softDelete(note.id)}
    onTogglePin={() => note && notesStore.togglePin(note.id)}
  />
</div>
