<script lang="ts">
  import UserCard, { type Timeframe } from "#lib/components/UserCard.svelte";
  import JeremyAvatar from "#lib/assets/images/image-jeremy.png";
  import TrackCard from "#lib/components/TrackCard.svelte";
  import Icon from "#lib/assets/images/icon-work.svg?url";

  let timeframe = $state<Timeframe | null>("weekly");
  console.log(Icon);
</script>

<header>
  <UserCard
    avatar={JeremyAvatar}
    name="Jeremy Robson"
    timeframe={(choice) => (timeframe = choice)}
  />
</header>
<main>
  <TrackCard icon={Icon} current={32} previous={36} />
</main>

<style lang="postcss">
  @reference "./layout.css";
  :global(body) {
    @apply bg-navy-950 px-3 py-[5.0625rem];
  }
</style>
