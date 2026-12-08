<script lang="ts">
  import UserCardButton from "./UserCardButton.svelte";

  export type Timeframe = "daily" | "weekly" | "monthly";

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
  class="bg-navy-900 rounded-[0.9375rem] min-h-[12.6875rem] flex flex-col gap-3"
>
  <div
    class="bg-purple-600 flex p-4 rounded-[0.9375rem] gap-3 items-center justify-center"
  >
    <img
      src={avatar}
      alt=""
      class="size-8 outline-3 rounded-full outline-white"
    />
    <h1 class="flex flex-col gap-1 preset-6 text-navy-200">
      Report for
      <span class="preset-4 text-white">{name}</span>
    </h1>
  </div>
  <div
    role="group"
    aria-label="Timeframe"
    class="text-purple-500 preset-5 flex justify-between"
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
