<script lang="ts">
  import Ellipsis from "#lib/assets/images/icon-ellipsis.svg?component";
  interface Props {
    icon: string;
    current: number;
    previous: number;
  }

  let { icon, current, previous }: Props = $props();
</script>

<section
  class="min-h-20 bg-orange-300 rounded-[0.9375rem] bg-no-repeat bg-position-[right_17.42px_top_-10.91px] flex items-end"
  style:background-image={`url("${icon}")`}
>
  <div
    class="bg-navy-900 w-full p-3 rounded-[0.9375rem] min-h-15.25 flex flex-col gap-1 justify-center"
  >
    <button
      class="cursor-pointer text-white preset-5 font-medium flex items-center justify-between w-full group"
    >
      Work
      <Ellipsis
        class="text-navy-200 group-hover:text-white transition-colors"
      />
    </button>
    <p class="text-white preset-3 flex items-center justify-between">
      {current}hrs
      <span class="preset-6 text-navy-200">Last Week - {previous}hrs</span>
    </p>
  </div>
</section>
