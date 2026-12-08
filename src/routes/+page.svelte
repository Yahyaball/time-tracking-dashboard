<script lang="ts">
  import UserCard, { type Timeframe } from "#lib/components/UserCard.svelte";
  import JeremyAvatar from "#lib/assets/images/image-jeremy.png";

  let timeframe = $state<Timeframe | null>("weekly");
</script>

<header>
  <UserCard
    avatar={JeremyAvatar}
    name="Jeremy Robson"
    timeframe={(choice) => (timeframe = choice)}
  />
</header>

<style lang="postcss">
  @reference "./layout.css";
  :global(body) {
    @apply bg-navy-950 px-3 py-[5.0625rem];
  }
</style>
