<script lang="ts">
  import { pushState } from '$app/navigation';
  import { page } from '$app/state';

  let dialog = $state<HTMLDialogElement>();

  function showItem(event: Event & { currentTarget: HTMLAnchorElement }, id: number) {
    event.preventDefault();
    const source = event.currentTarget;
    startViewTransition(source, dialog, () => {
      pushState(source.href, { selected: { id } });
      dialog!.showModal();
      // Should be event cancel not close on dialog, as close arrive after dialog has been closed.
      dialog!.addEventListener('cancel', closeDialog(source), { once: true });
    });
  }

  function closeDialog(target: HTMLElement) {
    return async (event: Event) => {
      event.preventDefault();
      startViewTransition(dialog, target, () => {
        dialog!.close();
        pushState('/', { selected: undefined });
      });
    };
  }

  async function startViewTransition(
    from: HTMLElement | undefined,
    to: HTMLElement | undefined,
    cb: () => Promise<void> | void
  ) {
    if (!document.startViewTransition) {
      await cb();
      return;
    }
    setFeaturedTransitionStyle(to, from);
    await document.startViewTransition(async () => {
      await cb();
      setFeaturedTransitionStyle(from, to);
    }).finished;
    setFeaturedTransitionStyle(to);
  }

  function setFeaturedTransitionStyle(from?: HTMLElement, to?: HTMLElement) {
    if (from) {
      from.style.viewTransitionName = '';
    }
    if (to) {
      to.style.viewTransitionName = 'featured';
    }
  }
</script>

<dialog class="card featured" bind:this={dialog} closedby="any">
  {page.state.selected?.id}
</dialog>

<ul>
  {#each { length: 50 }, index}
    {@const id = index + 1}
    <li>
      <a class="card" onclick={(e) => showItem(e, id)} href="/{id}">{id}</a>
    </li>
  {/each}
</ul>

<style>
  :global(body) {
    font-family:
      system-ui,
      -apple-system,
      sans-serif;
    background: #18171d;
    color: white;
  }
  ul {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    padding: 0;
    margin: 0;
    gap: 1rem;
  }

  li {
    display: contents;
  }

  .card {
    align-content: center;
    text-align: center;
    font-size: 2rem;
    color: inherit;
    text-decoration: none;
    aspect-ratio: 1;
    background: #28272d;
    border-radius: 4px;
  }

  .card.featured {
    width: 300px;
    height: 300px;
    top: 50%;
    translate: 0 -50%;
    border: 0;
  }

  dialog::backdrop {
    backdrop-filter: blur(5px);
  }
</style>
