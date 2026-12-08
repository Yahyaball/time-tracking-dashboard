<script lang="ts">
  import type { Snippet } from "svelte";

  interface Props {
    children?: Snippet;
    ariaPressed: boolean;
    onClick: () => void;
  }

  let { children, ariaPressed, onClick }: Props = $props();
</script>

<button
  type="button"
  aria-pressed={ariaPressed}
  onclick={onClick}
  class="cursor-pointer flex-1 aria-pressed:text-white hover:text-white transition-colors"
>
  {#if children}
    {@render children()}
  {/if}
</button>
