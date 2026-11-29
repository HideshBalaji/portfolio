<script>
  // Small drawn "screens" that stand in for screenshots on each project card.
  // They are diagrams of what the project does, not real captures.
  let { kind } = $props();

</script>

<svg class="screen" viewBox="0 0 320 180" aria-hidden="true">
  <rect width="320" height="180" fill="var(--screen)" />

  {#if kind === 'bench'}
    <!-- runtime comparison: 3.43 s against 0.48 s -->
    <text class="label" x="26" y="42">pandas</text>
    <rect x="26" y="50" width="240" height="20" rx="2" fill="var(--screen-ink)" opacity=".55" />
    <text class="label bright" x="274" y="64">3.43 s</text>
    <text class="label" x="26" y="98">Polars</text>
    <rect x="26" y="106" width="33.6" height="20" rx="2" fill="var(--hi)" />
    <text class="label bright" x="68" y="120">0.48 s</text>
    <text class="hand big" x="294" y="152" text-anchor="end">7× faster</text>
    <text class="label" x="26" y="152">NYC Taxi dataset</text>
  {/if}
</svg>

<style>
  .screen {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 3px;
  }

  .label {
    font-family: var(--type);
    font-size: 10.5px;
    fill: var(--screen-ink);
    opacity: 0.7;
  }
  .bright {
    opacity: 1;
  }
  .hand {
    font-family: var(--hand);
    font-size: 21px;
    fill: var(--screen-ink);
  }
  .big {
    font-size: 30px;
    fill: var(--hi);
  }
</style>
