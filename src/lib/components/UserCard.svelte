<script lang="ts">
  import UserCardButton from "./UserCardButton.svelte";
  import type { Timeframe } from "#lib/types.ts";

  interface Props {
    avatar: string;
    name: string;
    timeframe: (choice: Timeframe) => void;
  }

  let { avatar, name, timeframe }: Props = $props();
  let selectedTimeframe = $state<Timeframe>("weekly");

  function selectTimeframe(choice: Timeframe) {
    selectedTimeframe = choice;
    timeframe(choice);
  }
</script>

<section
  class="bg-navy-900 rounded-[0.9375rem] min-h-[12.6875rem] flex flex-col md:items-center lg:w-auto lg:h-full lg:items-start"
>
  <div
    class="bg-purple-600 flex p-4 rounded-[0.9375rem] gap-3 items-center justify-center md:justify-start md:w-full lg:flex-col lg:items-start lg:justify-start lg:gap-5 lg:h-44.25"
  >
    <img
      src={avatar}
      alt=""
      class="size-8 outline-3 rounded-full outline-white lg:shadow-[0_4px_4px_0_rgba(0,0,0,0.25)] lg:size-9.75"
    />
    <h1 class="flex flex-col gap-1 preset-6 text-navy-200 lg:gap-0">
      Report for
      <span class="preset-4 text-white lg:preset-2">{name}</span>
    </h1>
  </div>
  <div
    role="group"
    aria-label="Timeframe"
    class="text-purple-500 preset-5 flex justify-between md:justify-start lg:flex-col lg:justify-center lg:gap-[1.3125rem] lg:ml-4 flex-1"
  >
    <UserCardButton
      onClick={() => selectTimeframe("daily")}
      ariaPressed={selectedTimeframe === "daily"}
    >
      Daily
    </UserCardButton>
    <UserCardButton
      onClick={() => selectTimeframe("weekly")}
      ariaPressed={selectedTimeframe === "weekly"}
    >
      Weekly
    </UserCardButton>
    <UserCardButton
      onClick={() => selectTimeframe("monthly")}
      ariaPressed={selectedTimeframe === "monthly"}
    >
      Monthly
    </UserCardButton>
  </div>
</section>
