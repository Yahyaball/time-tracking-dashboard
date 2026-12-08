<script lang="ts">
  import Ellipsis from "#lib/assets/images/icon-ellipsis.svg?component";
  interface Props {
    icon: string;
    title: string;
    current: number;
    previous: number;
    label: string;
    bgColor: string;
  }

  let { icon, title, current, previous, label, bgColor }: Props = $props();
</script>

<section
  class={`${bgColor} min-h-20 rounded-[0.9375rem] bg-no-repeat bg-position-[right_17.42px_top_-10.91px] flex items-end md:min-h-[13.3125rem] md:bg-size-[57.48px] md:bg-position-[right_12.92px_top_-8.04px] lg:w-auto lg:h-30.5 hover:[&>div]:bg-navy-800 lg:bg-size-[78px] lg:bg-position-[right_17.42px_top_-10.91px]`}
  style:background-image={`url("${icon}")`}
>
  <div
    class="bg-navy-900 w-full p-3 rounded-[0.9375rem] min-h-15.25 flex flex-col gap-1 justify-center md:min-h-22.5 md:gap-2 lg:p-4 lg:min-h-25 lg:gap-3 transition-colors"
  >
    <button
      type="button"
      class="cursor-pointer text-white preset-5 font-medium flex items-center justify-between w-full group"
    >
      {title}
      <Ellipsis
        aria-hidden="true"
        class="text-navy-200 group-hover:text-white transition-colors"
      />
    </button>
    <p
      aria-live="polite"
      class="text-white preset-3 flex items-center justify-between md:flex-col md:items-start md:preset-1 md:justify-start md:gap-1"
    >
      <span class="sr-only">
        {current}
        {current === 1 ? "hour" : "hours"},
        {label} - {previous}
        {previous === 1 ? "hour" : "hours"}
      </span>
      <span aria-hidden="true">
        {current}{current === 1 ? "hr" : "hrs"}
      </span>
      <span aria-hidden="true" class="preset-6 text-navy-200">
        {label} - {previous}{previous === 1 ? "hr" : "hrs"}
      </span>
    </p>
  </div>
</section>
