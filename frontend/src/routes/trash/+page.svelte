<script lang="ts">
  import { notesStore, type Note } from '$lib/stores/notes';

  let trash = $state<Note[]>([]);

  $effect(() => {
    const stop = notesStore.subscribe((ns) => {
      trash = ns.filter(n => !!n.deletedAt);
    });
    return () => stop();
  });

  function restore(id: string) { notesStore.restore(id); }
  function destroy(id: string) { if (confirm('Permanently delete this note?')) notesStore.destroy(id); }
</script>

<svelte:head><title>Trash</title></svelte:head>

<section class="card" style="padding: 12px;">
  <h2 style="margin: 8px 0;">Trash</h2>
  {#if trash.length === 0}
    <p class="muted">Trash is empty.</p>
  {:else}
    <div class="trash-list">
      {#each trash as n (n.id)}
        <div class="trash-item">
          <div class="main">
            <strong>{n.title}</strong>
            <div class="muted" style="font-size:12px;">Deleted</div>
          </div>
          <div class="actions">
            <button class="btn btn-secondary" onclick={() => restore(n.id)}>Restore</button>
            <button class="btn" style="background: var(--error); color: white;" onclick={() => destroy(n.id)}>Delete</button>
          </div>
        </div>
      {/each}
    </div>
  {/if}
</section>

<style>
  .trash-list { display: grid; gap: 8px; }
  .trash-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px;
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
  }
  .actions { display: flex; gap: 8px; }
</style>
