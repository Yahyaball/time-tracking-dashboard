<script lang="ts">
  import UserCard from "#lib/components/UserCard.svelte";
  import type { Timeframe } from "#lib/types.ts";
  import JeremyAvatar from "#lib/assets/images/image-jeremy.png";
  import TrackCard from "#lib/components/TrackCard.svelte";
  import data from "#lib/data/data.json";

  // importing title icons
  import Work from "#lib/assets/images/icon-work.svg?url";
  import Play from "#lib/assets/images/icon-play.svg?url";
  import Study from "#lib/assets/images/icon-study.svg?url";
  import Exercise from "#lib/assets/images/icon-exercise.svg?url";
  import Social from "#lib/assets/images/icon-social.svg?url";
  import SelfCare from "#lib/assets/images/icon-self-care.svg?url";

  type DataItem = (typeof data)[number];

  let appState = $state(data);
  let timeframe = $state<Timeframe>("weekly");

  interface Styling {
    icon: string;
    color: string;
  }

  const styleNames: Record<DataItem["title"], Styling> = {
    Work: {
      icon: Work,
      color: "bg-orange-300",
    },
    Play: {
      icon: Play,
      color: "bg-blue-300",
    },
    Study: {
      icon: Study,
      color: "bg-pink-400",
    },
    Exercise: {
      icon: Exercise,
      color: "bg-green-400",
    },
    Social: {
      icon: Social,
      color: "bg-purple-700",
    },
    "Self Care": {
      icon: SelfCare,
      color: "bg-yellow-300",
    },
  };

  function getStats(item: DataItem, timeframe: Timeframe) {
    let label: string;
    switch (timeframe) {
      case "daily":
        label = "Yesterday";
        break;
      case "weekly":
        label = "Last Week";
        break;
      case "monthly":
        label = "Last Month";
        break;
    }
    const { current, previous } = item.timeframes[timeframe];
    return { current, previous, label };
  }
</script>

<div
  class="flex flex-col gap-3 md:w-76.5 lg:flex-row lg:w-[clamp(60rem,36rem+37.5vw,69.75rem)]"
>
  <header class="lg:flex-1/4">
    <UserCard
      avatar={JeremyAvatar}
      name="Jeremy Robson"
      timeframe={(choice: Timeframe) => (timeframe = choice)}
    />
  </header>
  <main class="lg:flex-3/4">
    <ul class="grid grid-cols-1 gap-3 md:grid-cols-3 h-full">
      {#each appState as item (item.title)}
        {@const stats = getStats(item, timeframe)}
        <li>
          <TrackCard
            icon={styleNames[item.title].icon}
            title={item.title}
            current={stats.current}
            previous={stats.previous}
            label={stats.label}
            bgColor={styleNames[item.title].color}
          />
        </li>
      {/each}
    </ul>
  </main>
</div>

<style lang="postcss">
  @reference "./layout.css";
  :global(body) {
    @apply bg-navy-950 px-3 py-[5.0625rem] md:px-0 md:py-8 md:flex md:items-center md:justify-center-safe md:min-h-dvh lg:p-0;
  }
</style>
