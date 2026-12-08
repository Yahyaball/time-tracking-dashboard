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
  class="cursor-pointer flex-1 aria-pressed:text-white hover:text-white transition-colors md:min-w-[6.8125rem] md:flex-initial lg:text-start"
>
  {#if children}
    {@render children()}
  {/if}
</button>
