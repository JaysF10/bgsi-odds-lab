<script>
  import {
    formatChancePercent,
    formatChanceFraction,
    formatMultiplier,
  } from "../../lib/formatUtils.js";
  import { calculateEggsPerSecond } from "../../lib/petUtils.js";
  import SmartImage from "../control/SmartImage.svelte";

  import tippy from "tippy.js";

  export let stats = {
    luck: 1,
    secretLuck: 1,
    infinityLuck: 1,
    shinyChance: 1 / 40,
    mythicChance: 1 / 100,
    getXlChanceForRarity: (rarity) => {
      return 1 / 200;
    },
    hatchSpeed: 1,
  };
  export let debugStats = null;
  export let eggsPerHatch = 1;
  export let hasIgnoreSecretPets = false;

  function tooltip(node, content) {
    const instance = tippy(node, { content, allowHTML: true });

    return {
      update(newContent) {
        instance.setContent(newContent);
      },
      destroy() {
        instance.destroy();
      },
    };
  }

  function headerLine(
    label,
    value,
    header = "In-Game Debug Stats",
    needDebug = true,
  ) {
    if (!debugStats && needDebug) {
      return label;
    }

    return `<div style="text-align:center;">
      <div>${label}</div>
      <div style="margin:4px 0;height:1px;background:rgba(255,255,255,0.15);"></div>
      <div style="opacity:0.85;font-size:0.85em;">${header}</div>
      <strong style="white-space:pre-line;">${value}</strong>
    </div>`;
  }
</script>

<div class="stats">
  <div
    class="stat"
    use:tooltip={headerLine(
      "Luck",
      debugStats &&
        formatChancePercent(debugStats.luck - 1, true, "floor", true),
    )}
  >
    <SmartImage
      base="assets/images/icons/luck"
      alt="Luck"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatChancePercent(stats.luck - 1, true, "floor", true)}</strong>
      {#if debugStats}
        <span class="debug-sub">
          Debug: {formatChancePercent(debugStats.luck - 1, true, "floor", true)}
        </span>
      {/if}
    </div>
  </div>

  <div
    class="stat"
    class:dimmed={hasIgnoreSecretPets}
    use:tooltip={headerLine(
      "Secret Luck",
      debugStats && formatMultiplier(debugStats.secretLuck, 3, "round"),
    )}
  >
    <SmartImage
      base="assets/images/icons/secret-luck"
      alt="Secret Luck"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatMultiplier(stats.secretLuck, 3, "round")}</strong>
      {#if debugStats}
        <span class="debug-sub">
          Debug: {formatMultiplier(debugStats.secretLuck, 3, "round")}
        </span>
      {/if}
    </div>
  </div>

  <div
    class="stat"
    class:dimmed={hasIgnoreSecretPets}
    use:tooltip={"Celestial Luck"}
  >
    <SmartImage
      base="assets/images/icons/celestial-luck"
      alt="Celestial Luck"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatMultiplier(stats.celestialLuck, 2, "ceil")}</strong>
    </div>
  </div>

  <div
    class="stat"
    class:dimmed={hasIgnoreSecretPets}
    use:tooltip={headerLine(
      "Infinity Luck",
      debugStats && formatMultiplier(debugStats.infinityLuck, 2, "ceil"),
    )}
  >
    <SmartImage
      base="assets/images/icons/infinity-luck"
      alt="Infinity Luck"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatMultiplier(stats.infinityLuck, 2, "ceil")}</strong>
      {#if debugStats}
        <span class="debug-sub">
          Debug: {formatMultiplier(debugStats.infinityLuck, 2, "ceil")}
        </span>
      {/if}
    </div>
  </div>

  <div
    class="stat"
    use:tooltip={headerLine(
      "Shiny Chance",
      debugStats && formatChanceFraction(debugStats.shinyChance),
    )}
  >
    <SmartImage
      base="assets/images/icons/shiny"
      alt="Shiny Chance"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatChanceFraction(stats.shinyChance)}</strong>
      {#if debugStats}
        <span class="debug-sub">
          Debug: {formatChanceFraction(debugStats.shinyChance)}
        </span>
      {/if}
    </div>
  </div>

  <div
    class="stat"
    use:tooltip={headerLine(
      "Mythic Chance",
      debugStats && formatChanceFraction(debugStats.mythicChance),
    )}
  >
    <SmartImage
      base="assets/images/icons/mythic"
      alt="Mythic Chance"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatChanceFraction(stats.mythicChance)}</strong>
      {#if debugStats}
        <span class="debug-sub">
          Debug: {formatChanceFraction(debugStats.mythicChance)}
        </span>
      {/if}
    </div>
  </div>

  <div class="stat" use:tooltip={"Shiny Mythic Chance"}>
    <SmartImage
      base="assets/images/icons/shiny-mythic"
      alt="Shiny Mythic Chance"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatChanceFraction(stats.shinyChance * stats.mythicChance)}</strong>
    </div>
  </div>

  <div
    class="stat"
    use:tooltip={headerLine(
      "XL Chance*",
      stats &&
        `Secret*: ${formatChanceFraction(stats.getXlChanceForRarity("secret"))}
        Legendary*: ${formatChanceFraction(stats.getXlChanceForRarity("legendary"))}
        Epic*: ${formatChanceFraction(stats.getXlChanceForRarity("epic"))}
        Rare*: ${formatChanceFraction(stats.getXlChanceForRarity("rare"))}
        Unique: ${formatChanceFraction(stats.getXlChanceForRarity("unique"))}
        Common: ${formatChanceFraction(stats.getXlChanceForRarity("common"))}
        \n*Some XL buffs are currently\nbugged and instead lower\nyour chances`,
      "",
      false,
    )}
  >
    <SmartImage
      base="assets/images/icons/xl"
      alt="XL Chance"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatChanceFraction(stats.getXlChanceForRarity("secret"))}</strong>
    </div>
  </div>

  <div
    class="stat"
    use:tooltip={headerLine(
      "Hatch Speed",
      debugStats &&
        formatChancePercent(debugStats.hatchSpeed, true, "round", true),
    )}
  >
    <SmartImage
      base="assets/images/icons/timer"
      alt="Hatch Speed"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{formatChancePercent(stats.hatchSpeed, true, "round", true)}</strong>
      {#if debugStats}
        <span class="debug-sub">
          Debug: {formatChancePercent(debugStats.hatchSpeed, true, "round", true)}
        </span>
      {/if}
    </div>
  </div>

  <div class="stat" use:tooltip={"Eggs Per Second"}>
    <SmartImage
      base="assets/images/icons/multi-egg"
      alt="Eggs Per Second"
      decoding="async"
      size="24px"
    />
    <div class="stat-values">
      <strong>{calculateEggsPerSecond(stats.hatchSpeed, eggsPerHatch).toFixed(2)} / s</strong>
    </div>
  </div>
</div>

<style>
  .stats {
    display: flex;
    justify-content: space-between;
    background: var(--menu-bg);
    box-shadow: var(--elevation);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
    padding: 0.65rem 0.9rem;
    width: 100%;
    position: sticky;
    top: 0.15rem;
    z-index: 10;
  }

  .stat {
    display: flex;
    align-items: center;
    gap: 0.45rem;
    flex: 1;
    justify-content: center;
  }

  .stat-values {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    line-height: 1.15;
  }

  .stat strong {
    display: inline-block;
    background: linear-gradient(90deg, #ff6b6b, #fff1f2, #fbbf24);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
    font-weight: 700;
    font-size: 0.9rem;
  }

  .debug-sub {
    font-size: 0.66rem;
    font-weight: 600;
    color: var(--secondary-text);
    opacity: 0.82;
    margin-top: 1px;
    white-space: nowrap;
  }

  .stat.dimmed {
    opacity: 0.4;
  }

  @media (max-width: 600px) {
    .stats {
      flex-wrap: wrap;
      gap: 0.45rem 0.25rem;
      padding: 0.55rem 0.5rem;
      position: static;
    }
    .stat {
      flex: 0 0 31%;
      min-width: 0;
      gap: 0.3rem;
    }
    .stat strong {
      font-size: 0.8rem;
    }
    .debug-sub {
      font-size: 0.6rem;
    }
  }
</style>
