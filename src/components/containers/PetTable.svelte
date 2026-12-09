<script>
  import { onMount } from "svelte";
  import {
    getPetsToDisplay,
    calculateMeanHatchTime,
    calculateHatchTime,
    insertAggregateRows,
    isSuperLegendaryEligible,
    isCelestialPet,
    isVoidPet,
    manualBountyPets,
  } from "../../lib/petUtils.js";
  import {
    formatChance,
    formatTime,
    formatChancePercent,
    formatChanceFraction,
    formatString,
  } from "../../lib/formatUtils.js";
  import { getCookie, setCookie, deleteCookie } from "../../lib/cookieUtils.js";
  import Checkbox from "../control/Checkbox.svelte";
  import Radio from "../control/Radio.svelte";
  import SmartImage from "../control/SmartImage.svelte";

  const defaultSettings = {
    chanceDisplayMode: "auto",
    timesDisplayMode: "range",
    showHatchingTimes: true,
    showAnySuperLegendary: true,
    showAnyLegendary: false,
    showAnySecret: false,
    showAnyCelestial: false,
    showAnyInfinity: false,
    showXL: false,
    hideNonSpecial: false,
    hideLegendary: false,
    showSuperLegendary: false,
  };

  export let stats;
  export let eggsPerHatch;
  export let selectedEggId;
  export let selectedWorldId;

  export let settings = { ...defaultSettings };

  let settingsOpen = false;
  let settingsButton;
  let settingsMenu;
  let settingsMenuPosition = { top: 0, right: 0 };
  let windowWidth = window.innerWidth;

  const settingsMenuMargin = 8;
  const settingsMenuGap = 4;
  const settingsMenuMaxHeight = 480;

  onMount(() => {
    try {
      const savedData = getCookie("hatching-helper-pet-table-settings");

      if (savedData) {
        settings = { ...defaultSettings, ...savedData.settings };
      }
    } catch {
      deleteCookie("hatching-helper-pet-table-settings");
    }

    const handleResize = () => {
      windowWidth = window.innerWidth;
    };

    const onScroll = () => {
      settingsOpen = false;
    };

    const onDocClick = (e) => {
      if (!settingsButton || settingsButton.contains(e.target)) {
        return;
      }

      if (settingsMenu && settingsMenu.contains(e.target)) {
        return;
      }

      settingsOpen = false;
    };

    // https://stackoverflow.com/a/69612018
    const onAnimationStart = (event) => {
      const isLegendaryAnimation = event.animationName.includes("legendaryHue");
      const isInfinityAnimation = event.animationName.includes("infinityWave");

      if (isLegendaryAnimation || isInfinityAnimation) {
        const elements = document.querySelectorAll(
          isLegendaryAnimation
            ? ".rarity-legendary"
            : ".rarity-infinity, .rarity-celestial, .rarity-void",
        );

        function getAnimation(element) {
          return element
            .getAnimations()
            .find((a) => a.animationName === event.animationName);
        }

        const animations = Array.from(elements)
          .map(getAnimation)
          .filter(Boolean);

        const maxCurrentTime = Math.max(
          ...animations.map((a) => a.currentTime ?? 0),
        );

        animations.forEach((a) => {
          a.currentTime = maxCurrentTime;
        });
      }
    };

    window.addEventListener("resize", handleResize);
    window.addEventListener("scroll", onScroll);
    document.addEventListener("click", onDocClick);
    document.addEventListener("animationstart", onAnimationStart);

    return () => {
      window.removeEventListener("resize", handleResize);
      window.removeEventListener("scroll", onScroll);
      document.removeEventListener("click", onDocClick);
      document.removeEventListener("animationstart", onAnimationStart);
    };
  });

  function saveSettings() {
    setCookie("hatching-helper-pet-table-settings", {
      settings,
    });
  }

    export function toggleSettings(anchorEl = settingsButton) {
    if (!settingsOpen && anchorEl) {
      const rect = anchorEl.getBoundingClientRect();
      const menuHeight = Math.min(
        settingsMenuMaxHeight,
        window.innerHeight - settingsMenuMargin * 2,
      );
      const openBelow =
        rect.bottom + settingsMenuGap + menuHeight <=
        window.innerHeight - settingsMenuMargin;
      settingsMenuPosition = {
        top: openBelow
          ? Math.max(settingsMenuMargin, rect.bottom + settingsMenuGap)
          : Math.max(
              settingsMenuMargin,
              rect.top - settingsMenuGap - menuHeight,
            ),
        left: Math.min(
          Math.max(settingsMenuMargin, rect.left),
          window.innerWidth - 240 - settingsMenuMargin,
         ),
      };
    }

    settingsOpen = !settingsOpen;
  let confirmReset = false;
  let resetTimer;

  function handleResetAllSettings() {
    if (!confirmReset) {
      confirmReset = true;
      clearTimeout(resetTimer);
      resetTimer = setTimeout(() => {
        confirmReset = false;
      }, 4000);
      return;
    }

    try {
      document.cookie.split(";").forEach((c) => {
        const name = c.split("=")[0].trim();
        if (name) {
          document.cookie = `${name}=;expires=Thu, 01 Jan 1970 00:00:00 GMT;path=/`;
        }
      });
      localStorage.clear();
      sessionStorage.clear();
    } catch (e) {}

    window.location.reload();
  }

  }
  $: basePets =
    stats && selectedEggId && selectedWorldId && $manualBountyPets
      ? getPetsToDisplay(selectedEggId, selectedWorldId, stats)
      : [];

  $: petsWithAggregates =
    basePets.length > 0
      ? insertAggregateRows(basePets, {
          anyLegendary: settings.showAnyLegendary,
          anySuperLegendary: settings.showAnySuperLegendary,
          anySecret: settings.showAnySecret,
          anyCelestial: settings.showAnyCelestial,
          anyInfinity: settings.showAnyInfinity,
          superLegendaryOnly: settings.showSuperLegendary,
        })
      : [];

  $: filteredPets = settings.hideNonSpecial
    ? petsWithAggregates.filter((p) =>
        ["legendary", "secret", "infinity"].includes(p.rarity),
      )
    : petsWithAggregates;

  $: if (settings.hideLegendary) {
    filteredPets = filteredPets.filter((p) => {
      if (p.rarity !== "legendary") {
        return true;
      }

      if (settings.showSuperLegendary && isSuperLegendaryEligible(p)) {
        return true;
      }

      return false;
    });
  }

  function displayChance(value) {
    if (settings.chanceDisplayMode === "percent") {
      return formatChancePercent(value);
    }

    if (settings.chanceDisplayMode === "fraction") {
      return formatChanceFraction(value, "ceil");
    }

    return formatChance(value);
  }

  function displayTime(value) {
    if (settings.timesDisplayMode === "median") {
      return calculateHatchTime(value, stats.hatchSpeed, eggsPerHatch, 0.5);
    }

    if (settings.timesDisplayMode === "range") {
      return [
        calculateHatchTime(value, stats.hatchSpeed, eggsPerHatch, 0.5),
        calculateHatchTime(value, stats.hatchSpeed, eggsPerHatch, 0.9),
      ];
    }

    return calculateMeanHatchTime(value, stats.hatchSpeed, eggsPerHatch);
  }

  function toggle(key) {
    settings = { ...settings, [key]: !settings[key] };
    saveSettings();
  }

  function setChanceDisplayMode(mode) {
    settings = { ...settings, chanceDisplayMode: mode };
    saveSettings();
  }

  function setTimesDisplayMode(mode) {
    settings = { ...settings, timesDisplayMode: mode };
    saveSettings();
  }

  const pickNormal = (pet) => {
    if (settings.showSuperLegendary && settings.showXL) {
      return pet.finalXLSuperLegendaryChance;
    }

    if (settings.showSuperLegendary) {
      return pet.finalSuperLegendaryChance;
    }

    if (settings.showXL) {
      return pet.finalXLChance;
    }

    return pet.finalChance;
  };

  const pickShiny = (pet) => {
    if (settings.showSuperLegendary && settings.showXL) {
      return pet.finalShinyXLSuperLegendaryChance;
    }

    if (settings.showSuperLegendary) {
      return pet.finalShinySuperLegendaryChance;
    }

    if (settings.showXL) {
      return pet.finalShinyXLChance;
    }

    return pet.finalShinyChance;
  };

  const pickMythic = (pet) => {
    if (settings.showSuperLegendary && settings.showXL) {
      return pet.finalMythicXLSuperLegendaryChance;
    }

    if (settings.showSuperLegendary) {
      return pet.finalMythicSuperLegendaryChance;
    }

    if (settings.showXL) {
      return pet.finalMythicXLChance;
    }

    return pet.finalMythicChance;
  };

  const pickShinyMythic = (pet) => {
    if (settings.showSuperLegendary && settings.showXL) {
      return pet.finalShinyMythicXLSuperLegendaryChance;
    }

    if (settings.showSuperLegendary) {
      return pet.finalShinyMythicSuperLegendaryChance;
    }

    if (settings.showXL) {
      return pet.finalShinyMythicXLChance;
    }

    return pet.finalShinyMythicChance;
  };

  function getRarityLabel(pet) {
    if (isVoidPet(pet)) {
      return "void";
    }

    return isCelestialPet(pet) ? "celestial" : pet.rarity;
  }
</script>

<div class="pet-table-wrapper">
  <div class="pet-table-container">
    <table class="pet-table">
      <thead>
        <tr>
          <th>Pet</th>
          <th>Normal</th>
          <th>Shiny</th>
          <th>Mythic</th>
          <th>
            <div class="th-content">
              <span class="th-title">Shiny Mythic</span>
              <button
                class="settings-btn"
                bind:this={settingsButton}
                on:click={toggleSettings}
              >
                ⚙️ <span class="settings-label">Settings</span>
              </button>
            </div>
          </th>
        </tr>
      </thead>
      <tbody>
        {#each filteredPets as pet (pet.id || pet.__aggregateId || pet.rarity)}
          <tr>
            <td>
              <div class="pet-name">
                {#if pet.__aggregate}
                  <div
                    class={"aggregate-dot " +
                      (pet.rarity === "infinity"
                        ? "aggregate-infinity"
                        : isCelestialPet(pet)
                          ? "aggregate-celestial"
                          : "rarity-" + getRarityLabel(pet))}
                  ></div>
                  <div class="pet-info">
                    <span class="name">
                      {formatString(
                        pet.name,
                        Math.floor(Math.max((windowWidth / 100) * 1.3, 18)),
                      )}
                    </span>
                    <span class="rarity-badge rarity-{getRarityLabel(pet)}">
                      {#if settings.showSuperLegendary && isSuperLegendaryEligible(pet)}
                        Super
                      {/if}
                      {#if settings.showXL}
                        <strong class="rarity-{getRarityLabel(pet)}">XL</strong>
                      {/if}
                      {getRarityLabel(pet)}
                    </span>
                  </div>
                {:else}
                  <SmartImage
                    base={pet.img}
                    placeholder="pet"
                    alt={pet.name || pet.rarity}
                    decoding="async"
                    size="32px"
                    zoom={settings.showXL ? 2 : 1}
                    overlayBase={settings.showSuperLegendary &&
                    isSuperLegendaryEligible(pet)
                      ? "assets/images/icons/super-star"
                      : null}
                    overlayAlt="Super legendary"
                    overlaySize={settings.showXL ? "14px" : "10px"}
                  />
                  <div class="pet-info">
                    <span class="name">
                      {formatString(
                        pet.name,
                        Math.floor(Math.max((windowWidth / 100) * 1.3, 18)),
                      )}
                    </span>
                    <span class="rarity-badge rarity-{getRarityLabel(pet)}">
                      {#if settings.showSuperLegendary && isSuperLegendaryEligible(pet)}
                        Super
                      {/if}
                      {#if settings.showXL}
                        <strong class="rarity-{getRarityLabel(pet)}">XL</strong>
                      {/if}
                      {getRarityLabel(pet)}
                    </span>
                  </div>
                {/if}
              </div>
            </td>

            <td>
              {#if pickNormal(pet) >= 0}
                <div class="chance-time">
                  <div>
                    {displayChance(pickNormal(pet))}
                  </div>
                  {#if settings.showHatchingTimes}
                    <div class="time">
                      {formatTime(displayTime(pickNormal(pet)))}
                    </div>
                  {/if}
                </div>
              {:else}
                -
              {/if}
            </td>
            <td>
              {#if pickShiny(pet) >= 0}
                <div class="chance-time">
                  <div>
                    {displayChance(pickShiny(pet))}
                  </div>
                  {#if settings.showHatchingTimes}
                    <div class="time">
                      {formatTime(displayTime(pickShiny(pet)))}
                    </div>
                  {/if}
                </div>
              {:else}
                -
              {/if}
            </td>
            <td>
              {#if pickMythic(pet) >= 0}
                <div class="chance-time">
                  <div>
                    {displayChance(pickMythic(pet))}
                  </div>
                  {#if settings.showHatchingTimes}
                    <div class="time">
                      {formatTime(displayTime(pickMythic(pet)))}
                    </div>
                  {/if}
                </div>
              {:else}
                -
              {/if}
            </td>
            <td>
              {#if pickShinyMythic(pet) >= 0}
                <div class="chance-time">
                  <div>
                    {displayChance(pickShinyMythic(pet))}
                  </div>
                  {#if settings.showHatchingTimes}
                    <div class="time">
                      {formatTime(displayTime(pickShinyMythic(pet)))}
                    </div>
                  {/if}
                </div>
              {:else}
                -
              {/if}
            </td>
          </tr>
        {/each}
      </tbody>
    </table>
  </div>

  {#if settingsOpen}
    <div
      class="settings-menu"
      bind:this={settingsMenu}
      style="position: fixed; top: {settingsMenuPosition.top}px; left: {settingsMenuPosition.left}px;"
    >
      <div class="section">
        <div class="section-title">Chance display</div>
        <label class="row">
          <Radio
            name="chanceMode"
            value="auto"
            checked={settings.chanceDisplayMode === "auto"}
            onChange={() => setChanceDisplayMode("auto")}
            size="sm"
          />
          <span>Auto</span>
        </label>
        <label class="row">
          <Radio
            name="chanceMode"
            value="percent"
            checked={settings.chanceDisplayMode === "percent"}
            onChange={() => setChanceDisplayMode("percent")}
            size="sm"
          />
          <span>Percent</span>
        </label>
        <label class="row">
          <Radio
            name="chanceMode"
            value="fraction"
            checked={settings.chanceDisplayMode === "fraction"}
            onChange={() => setChanceDisplayMode("fraction")}
            size="sm"
          />
          <span>Fraction</span>
        </label>
      </div>

      <div class="section">
        <div class="section-title">Hatching time</div>
        <label class="row">
          <Radio
            name="timesMode"
            value="mean"
            checked={settings.timesDisplayMode === "mean"}
            onChange={() => setTimesDisplayMode("mean")}
            size="sm"
          />
          <span>Mean</span>
        </label>
        <label class="row">
          <Radio
            name="timesMode"
            value="median"
            checked={settings.timesDisplayMode === "median"}
            onChange={() => setTimesDisplayMode("median")}
            size="sm"
          />
          <span>Median</span>
        </label>
        <label class="row">
          <Radio
            name="timesMode"
            value="range"
            checked={settings.timesDisplayMode === "range"}
            onChange={() => setTimesDisplayMode("range")}
            size="sm"
          />
          <span>Range</span>
        </label>
      </div>

      <div class="section">
        <div class="section-title">Visibility</div>
        <label class="row">
          <Checkbox
            id="showHatchingTimes"
            checked={settings.showHatchingTimes}
            onChange={() => toggle("showHatchingTimes")}
            size="sm"
          />
          <span>Hatching times</span>
        </label>
        <label class="row">
          <Checkbox
            id="showXL"
            checked={settings.showXL}
            onChange={() => toggle("showXL")}
            size="sm"
          />
          <span>XL</span>
        </label>
        <label class="row">
          <Checkbox
            id="showSuperLegendary"
            checked={settings.showSuperLegendary}
            onChange={() => toggle("showSuperLegendary")}
            size="sm"
          />
          <span>Super Legendary</span>
        </label>
        <label class="row">
          <Checkbox
            id="showAnyLegendary"
            checked={settings.showAnyLegendary}
            onChange={() => toggle("showAnyLegendary")}
            size="sm"
          />
          <span>Any Legendary</span>
        </label>
        <label class="row">
          <Checkbox
            id="showAnySuperLegendary"
            checked={settings.showAnySuperLegendary}
            onChange={() => toggle("showAnySuperLegendary")}
            size="sm"
          />
          <span>Any Super Legendary</span>
        </label>

        <label class="row">
          <Checkbox
            id="showAnySecret"
            checked={settings.showAnySecret}
            onChange={() => toggle("showAnySecret")}
            size="sm"
          />
          <span>Any Secret+</span>
        </label>
        <label class="row">
          <Checkbox
            id="showAnyCelestial"
            checked={settings.showAnyCelestial}
            onChange={() => toggle("showAnyCelestial")}
            size="sm"
          />
          <span>Any Celestial+</span>
        </label>
        <label class="row">
          <Checkbox
            id="showAnyInfinity"
            checked={settings.showAnyInfinity}
            onChange={() => toggle("showAnyInfinity")}
            size="sm"
          />
          <span>Any Infinity+</span>
        </label>

        <div class="section-title">Filters</div>
        <label class="row">
          <Checkbox
            id="hideNonSpecial"
            checked={settings.hideNonSpecial}
            onChange={() => toggle("hideNonSpecial")}
            size="sm"
          />
          <span>Hide non-special pets</span>
        </label>
        <label class="row">
          <Checkbox
            id="hideLegendary"
            checked={settings.hideLegendary}
            onChange={() => toggle("hideLegendary")}
            size="sm"
          />
          <span>Hide legendary pets</span>
        </label>
      </div>
      <div class="section reset-section">
        <div class="section-title">Reset</div>
        <p class="reset-warning">
          Clears all saved hatching settings, potions, events, and table options back to default.
        </p>
        <button
          type="button"
          class="reset-all-btn"
          class:confirming={confirmReset}
          on:click|stopPropagation={handleResetAllSettings}
        >
          {confirmReset ? "⚠️ Tap Again to Confirm Reset" : "Reset All Settings to Default"}
        </button>
      </div>
    </div>
  {/if}
</div>

<style>
  .pet-table-wrapper {
    position: relative;
}
    .settings-btn {
    white-space: nowrap !important;
    width: auto !important;
    right: 18px !important;
    background: linear-gradient(135deg, rgba(220, 38, 38, 0.45), rgba(245, 158, 11, 0.3)) !important;
    color: #ffffff !important;
    border: 1.5px solid rgba(248, 113, 113, 0.65) !important;
    border-radius: 999px !important;
    padding: 0.25rem 0.65rem !important;
    font-size: 0.72rem !important;
    font-weight: 700 !important;
    cursor: pointer;
    transition: all 0.2s ease;
    box-shadow: 0 0 14px rgba(220, 38, 38, 0.45), inset 0 0 8px rgba(251, 191, 36, 0.25) !important;
  }

  .settings-btn:hover {
    border-color: #fbbf24;
    background: linear-gradient(135deg, rgba(220, 38, 38, 0.65), rgba(245, 158, 11, 0.45));
    box-shadow: 0 0 18px rgba(245, 158, 11, 0.6);
  }
  .settings-label {
    display: inline-block;
    background: linear-gradient(90deg, #ff6b6b, #fff1f2, #fbbf24);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
}
  .pet-table-container {
    max-width: 100%;
    overflow-x: auto;
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
    box-shadow: var(--elevation);
}
  .pet-table {
    width: 100%;
    min-width: 850px;
    border-collapse: collapse;
    color: var(--primary-text);
  }

  .pet-table thead {
    background: color-mix(in srgb, var(--accent) 10%, var(--menu-bg));
  }

  .pet-table th,
  .pet-table td {
    padding: 0.75rem 0.5rem 0.75rem 0.75rem;
    min-width: 19.5%;
    text-align: left;
    vertical-align: middle;
    border-bottom: 1px solid var(--border);
  }

  .pet-table th:first-child,
  .pet-table td:first-child {
    min-width: 22%;
  }

  .pet-table th:not(:first-child),
  .pet-table td:not(:first-child) {
    padding: 0.1rem;
    text-align: center;
  }

  .pet-table th {
    font-size: 1.05rem;
    font-weight: 600;
  }

  .pet-table tbody tr {
    transition: background-color 0.2s ease;
  }

  .pet-table tbody tr:hover {
    background-color: color-mix(in srgb, var(--accent) 5%, transparent);
  }

  .pet-table tbody tr:last-child td {
    border-bottom: none;
  }

  .th-content {
    position: relative;
    display: block;
    min-height: 28px;
  }

  .th-title {
    position: absolute;
    left: 50%;
    top: 50%;
    max-width: calc(100% - 40px);
    transform: translate(-50%, -50%);
    text-align: center;
    white-space: nowrap;
  }

  .settings-btn {
    position: absolute;
    top: 50%;
    right: 0.25rem;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 28px;
    height: 28px;
    padding: 0;
    transform: translateY(-50%);
    background: none;
    border: 0;
    border-radius: var(--radius-md);
    font-size: 20px;
    line-height: 1;
    cursor: pointer;
    transition: background-color 0.2s ease;
  }

  .settings-btn:hover {
    background: color-mix(in srgb, var(--accent) 15%, transparent);
  }

  .settings-menu {
    position: fixed;
    z-index: 1000;
    width: min(240px, calc(100vw - 1rem));
    max-height: min(480px, calc(100vh - 1rem));
    overflow-y: auto;
    overscroll-behavior: contain;
    padding: 0.5rem;
    background: var(--menu-bg);
    border: 1px solid var(--border);
    border-radius: var(--radius-md);
    color: var(--primary-text);
    box-shadow: var(--elevation);
  }

  .section {
    padding: 0.5rem;
  }

  .section-title {
    margin-bottom: 0.4rem;
    font-size: 0.9rem;
    font-weight: 600;
    opacity: 0.9;
  }

  .row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.25rem 0;
    font-size: 0.95rem;
    font-weight: 700;
    cursor: pointer;
  }

  .pet-name {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  .aggregate-dot {
    width: 32px;
    height: 32px;
    border: 2px solid currentColor;
    border-radius: 50%;
  }

  .aggregate-celestial {
    color: #9ddffd;
    animation: celestialHue 3s linear infinite;
  }

  .aggregate-infinity {
    color: red 0%;
    animation: infinityHue 3s linear infinite;
  }

  .pet-info {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .name {
    white-space: pre;
    font-weight: 600;
  }

  .rarity-badge {
    width: fit-content;
    padding: 0.125rem 0.375rem;
    background: transparent;
    border: 1px solid currentColor;
    border-radius: 4px;
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: capitalize;
  }

  .rarity-badge strong {
    font-size: inherit;
    line-height: 1;
  }

  .chance-time {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .time {
    font-size: 0.85rem;
    opacity: 0.8;
  }

  .rarity-common {
    color: var(--rarity-common);
  }

  .rarity-unique {
    color: var(--rarity-unique);
  }

  .rarity-rare {
    color: var(--rarity-rare);
  }

  .rarity-epic {
    color: var(--rarity-epic);
  }

  .rarity-secret {
    color: var(--rarity-secret);
  }

  .rarity-legendary {
    color: hsl(var(--legendary-hue) 100% 60%);
    animation: legendaryHue 6s linear infinite;
  }

  /* https://stackoverflow.com/a/54702294 */
  .rarity-infinity {
    background: linear-gradient(90deg, red 0%, #6401ff 50%, red 100%);
    background-size: 400% 100%;
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
    border-color: var(--rarity-infinity-border);
    animation: infinityWave 8s linear infinite;
  }

  .rarity-celestial {
    background: linear-gradient(90deg, #9ddffd 0%, #ff9bf7 50%, #9ddffd 100%);
    background-size: 400% 100%;
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
    border-color: var(--rarity-infinity-border);
    animation: infinityWave 8s linear infinite;
  }

  .rarity-void {
    background: linear-gradient(90deg, #2b00f7 0%, #e400ff 50%, #2b00f7 100%);
    background-size: 400% 100%;
    background-clip: text;
    -webkit-background-clip: text;
    color: transparent;
    border-color: var(--rarity-infinity-border);
    animation: infinityWave 8s linear infinite;
  }

  @property --legendary-hue {
    syntax: "<number>";
    inherits: false;
    initial-value: 0;
  }

  @keyframes legendaryHue {
    0% {
      --legendary-hue: 0;
    }
    50% {
      --legendary-hue: 180;
    }
    100% {
      --legendary-hue: 360;
    }
  }

  @keyframes infinityWave {
    0% {
      background-position: 0% 0;
    }
    100% {
      background-position: -400% 0;
    }
  }

  @keyframes celestialHue {
    0% {
      color: #9ddffd;
    }
    50% {
      color: #ff9bf7;
    }
    100% {
      color: #9ddffd;
    }
  }

  @keyframes infinityHue {
    0% {
      color: red;
    }
    50% {
      color: #6401ff;
    }
    100% {
      color: red;
    }
  }
  /* BGSI Odds Lab - Festive Christmas Card Grid Layout */
  .pet-table,
  .pet-table thead,
  .pet-table tbody {
    display: block;
    width: 100%;
  }
  .pet-table thead tr {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.5rem 0.75rem;
    margin-bottom: 0.75rem;
    background: rgba(220, 38, 38, 0.16);
    border: 1px solid var(--border);
    border-radius: 12px;
  }
  .pet-table thead th {
    flex: 1;
    font-size: 0.85rem;
    text-transform: uppercase;
    letter-spacing: 0.05rem;
  }
  .pet-table tbody {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 0.85rem;
  }
  .pet-table tbody tr {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.5rem;
    padding: 0.85rem;
    background: linear-gradient(145deg, rgba(52, 14, 24, 0.92), rgba(28, 10, 16, 0.94));
    border: 1.5px solid var(--border);
    border-radius: 16px;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
    transition: transform 0.2s ease, border-color 0.2s ease;
  }
  .pet-table tbody tr:hover {
    transform: translateY(-3px);
    border-color: #fbbf24;
    background: linear-gradient(145deg, rgba(72, 18, 30, 0.95), rgba(38, 12, 20, 0.96));
  }
  .pet-table td {
    border: none !important;
    padding: 0.45rem !important;
    background: rgba(22, 8, 13, 0.6);
    border-radius: 10px;
  }
  .pet-table td:first-child {
    grid-column: 1 / -1;
    min-width: 100% !important;
    background: rgba(220, 38, 38, 0.14);
    padding: 0.6rem !important;
  }
  .pet-table thead th:not(:last-child) { display: none; }
  .pet-table thead tr { justify-content: flex-end; background: transparent; border: none; padding: 0; margin-bottom: 0.4rem; }
  .pet-table thead th:last-child { flex: 0 0 auto; font-size: 0; }
  .pet-table thead th:last-child button { font-size: 1rem; }
  .pet-table td:nth-child(2)::before { content: "NORMAL"; display: block; font-size: 0.65rem; font-weight: 700; color: var(--secondary-text); margin-bottom: 2px; }
  .pet-table td:nth-child(3)::before { content: "SHINY"; display: block; font-size: 0.65rem; font-weight: 700; color: #facc15; margin-bottom: 2px; }
  .pet-table td:nth-child(4)::before { content: "MYTHIC"; display: block; font-size: 0.65rem; font-weight: 700; color: #f472b6; margin-bottom: 2px; }
  .pet-table td:nth-child(5)::before { content: "SHINY MYTHIC"; display: block; font-size: 0.65rem; font-weight: 700; color: #38bdf8; margin-bottom: 2px; }
  @media (max-width: 600px) {
    .pet-table tbody {
      grid-template-columns: 1fr;
    }
  }
  .settings-btn {
    display: none !important;
  }
  .reset-section {
    border-top: 1px solid rgba(255, 255, 255, 0.14);
    padding-top: 8px;
    margin-top: 6px;
  }

  .reset-warning {
    margin: 2px 0 8px;
    font-size: 0.74rem;
    line-height: 1.35;
    color: rgba(255, 255, 255, 0.72);
  }

  .reset-all-btn {
    width: 100%;
    padding: 7px 10px;
    border-radius: 8px;
    border: 1px solid rgba(248, 113, 113, 0.55);
    background: rgba(220, 38, 38, 0.18);
    color: #fecaca;
    font-size: 0.78rem;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.15s ease, border-color 0.15s ease, transform 0.1s ease;
  }

  .reset-all-btn:hover {
    background: rgba(220, 38, 38, 0.32);
    border-color: rgba(248, 113, 113, 0.85);
  }

  .reset-all-btn.confirming {
    background: rgba(220, 38, 38, 0.75);
    border-color: #fca5a5;
    color: #ffffff;
  }
</style>
