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
  {:else if kind === 'log'}
    <!-- a DM thread with the bot: a /jot, its reply, a plain DM saved as an entry -->
    <rect x="22" y="20" width="176" height="26" rx="4" fill="var(--screen-ink)" opacity=".12" />
    <text class="label bright" x="32" y="37"
      >/jot <tspan opacity=".75">first 5k run</tspan> <tspan class="tag">#health</tspan></text
    >
    <text class="label" x="32" y="62">↳ saved #41 · Sat 28 Nov</text>
    <rect x="22" y="74" width="214" height="26" rx="4" fill="var(--screen-ink)" opacity=".12" />
    <text class="label bright" x="32" y="91">rain all day. finished the book.</text>
    <rect x="32" y="106" width="46" height="16" rx="8" fill="none" stroke="var(--hi)" />
    <text class="label tag" x="55" y="117.5" text-anchor="middle">noted</text>
    <text class="label" x="22" y="156">/stats</text>
    <text class="hand big" x="298" y="156" text-anchor="end">12-day streak</text>
  {:else if kind === 'clock'}
    <!-- an ordinary shell session with the clock drawn over the top corner -->
    <rect x="186" y="14" width="120" height="22" rx="2" fill="none" stroke="var(--hi)" />
    <text class="label tag" x="246" y="29" text-anchor="middle">Sun 29 Nov 14:05</text>
    <text class="label bright" x="22" y="58">$ tui-clock install</text>
    <text class="label" x="34" y="76">added block to ~/.zshrc</text>
    <text class="label bright" x="22" y="96">$ cargo test</text>
    <text class="label" x="34" y="114">test result: ok</text>
    <text class="label bright" x="22" y="134">$</text>
    <rect x="34" y="125" width="7" height="12" fill="var(--screen-ink)" />
    <text class="hand big" x="298" y="162" text-anchor="end">in every terminal</text>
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
  .tag {
    fill: var(--hi);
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
