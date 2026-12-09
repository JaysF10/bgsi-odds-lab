<script>
  import "./debug.js";
  import { onMount } from "svelte";
  import { loadData, isDataLoaded, dataError } from "./lib/dataStore.js";
  import UserInput from "./components/containers/UserInput.svelte";
  import StatsBar from "./components/containers/StatsBar.svelte";
  import PetTable from "./components/containers/PetTable.svelte";
  import SmartImage from "./components/control/SmartImage.svelte";
  import InfoOverlay from "./components/overlays/InfoOverlay.svelte";

  import "tippy.js/dist/tippy.css";

  let stats;
  let debugStats;
  let eggsPerHatch;
  let selectedEggId;
  let selectedWorldId;
  let selectedEventId;
  let showInfo = false;
  let settings;
let showHatchingSettings = true;

  $: hasIgnoreSecretPets = selectedEggId === "infinity-egg";
      $: hatchingNote = `${
    settings?.timesDisplayMode === "range"
      ? "There is a 50% chance to hatch the pet before the range starts and 90% before it ends."
      : settings?.timesDisplayMode === "median"
        ? "There is a 50% chance to hatch the pet before or by the listed median time."
        : "There is a 63.2% chance to hatch the pet before or by the listed average (mean) time."
  }`;
  let petTable;

  onMount(() => {
    loadData();
  });
</script>

<main>
  {#if $dataError}
    <div class="center-container">
      <div class="error-card">
        <div class="error-icon">⚠️</div>
        <h2>Unable to Load Data</h2>
        <p>{$dataError}</p>
        <button class="retry-btn" on:click={() => loadData()}>
          Try Again
        </button>
      </div>
    </div>
{:else if $isDataLoaded}
      <div class="lab-header">
      <button
        class="header-settings-btn header-hatching-btn"
        on:click={() => (showHatchingSettings = !showHatchingSettings)}
      >
     ⚙️  <span class="settings-label">Hatching {showHatchingSettings ? "▼" : "▶"}</span>
      </button>
      <h1>BGSI Odds Lab</h1>
      <button
        class="header-settings-btn"
        on:click|stopPropagation={(e) => petTable?.toggleSettings(e.currentTarget)}
      >
        ⚙️ <span class="settings-label">Settings</span>
      </button>
    </div>
        <StatsBar {stats} {debugStats} {eggsPerHatch} {hasIgnoreSecretPets} />
    <div class="container">
      <div class="left-pane" style:display={showHatchingSettings ? "block" : "none"}>
        <UserInput
          bind:stats
          bind:debugStats
          bind:eggsPerHatch
          bind:selectedEggId
          bind:selectedWorldId
          bind:selectedEventId
        />
      </div>

      <section class="right-pane">

        <div class="pet-table-header">
          <h2>Pet Table</h2>
        </div>

                <PetTable
          bind:this={petTable}
          {stats}
          {eggsPerHatch}
          {selectedEggId}
          {selectedWorldId}
          bind:settings
        />

        <div class="notes-card">
          <div class="pro-tip-banner">
            <span class="tip-badge">💡 TIPS</span>
            <div class="tip-list">
              <p>
                For <strong>Shrine Blessing</strong> and <strong>Dreamer Blessing</strong>, enter your current <strong>shrine level (1–50 max)</strong> instead of the percentage.
              </p>
              <p>
                Use <strong>⚙️ Settings</strong> (top left) to filter which pets and rarities show in the pet table, or switch between range, median, and mean hatching times.
              </p>
<p>
  <strong>Any [Rarity] Toggles:</strong> Combines the odds of all pets in that rarity tier so you can see your total chance and time to hatch <em>any</em> drop of that tier (shown when an egg has 2+ pets in that tier).
</p>
            </div>
          <div class="footer-notes-list">
            <div class="footer-note">
              <span class="note-star">*</span>
              <p>{hatchingNote}</p>
            </div>
            <div class="footer-note">
              <span class="note-star">**</span>
              <p>
                Shiny chance is adjusted to reflect the guaranteed shiny pet every
                75th egg from Golden Egg mastery.
              </p>
            </div>
            <div class="footer-note">
              <span class="note-star">***</span>
              <p>
                Luck may be adjusted to reflect the average from burst blessing.
              </p>
            </div>
          </div>
        </div>
      </section>

    </div>

    <div class="info-container">
      <button class="info-btn" on:click={() => (showInfo = true)}>
        <SmartImage
          base="assets/images/icons/info"
          alt="info"
          decoding="async"
          size="32px"
        />
      </button>
    </div>

    <InfoOverlay bind:open={showInfo} />
  {:else}
    <div class="center-container">
      <div class="loading-card">
        <div class="spinner"></div>
        <p>Loading data...</p>
      </div>
    </div>
  {/if}
</main>

<style>
  .container {
    display: flex;
    flex-direction: row-reverse;
    gap: 0.75rem;
    align-items: stretch;
    width: 100%;
    margin: 0.5rem 0 0;
  }
  .lab-header {
    position: relative;
}
      .header-settings-btn {
    position: absolute;
    left: 14px;
    top: 50%;
    transform: translateY(-50%);
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    background: linear-gradient(135deg, rgba(220, 38, 38, 0.45), rgba(245, 158, 11, 0.3));
    border: 1.5px solid rgba(248, 113, 113, 0.65);
    border-radius: 999px;
    padding: 0.3rem 0.75rem;
    font-size: 0.78rem;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 0 14px rgba(220, 38, 38, 0.45), inset 0 0 8px rgba(251, 191, 36, 0.25);
    transition: all 0.2s ease;
  }
  .header-hatching-btn {
    left: auto;
    right: 14px;
  }
  .header-settings-btn:hover {
    border-color: #fbbf24;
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

  .tip-list {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
  }

    @media (max-width: 400px) {
    .lab-header {
      padding-left: 6.2rem;
      padding-right: 6.2rem;
    }
    .header-settings-btn {
      left: 10px;
      padding: 0.25rem 0.6rem;
      font-size: 0.72rem;
    }
    .header-hatching-btn {
      left: auto;
      right: 10px;
    }
  }
  .lab-header {
    z-index: 100;
    text-align: center;
    padding: 0.75rem 1rem;
    margin-bottom: 0.5rem;
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
  }
      .lab-header h1 {
    display: inline-block;
    margin: 0;
    font-size: 1.35rem;
    background: linear-gradient(90deg, #ff6b6b, #fff1f2, #fbbf24);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
  }
  .lab-header p {
    margin: 0.25rem 0 0;
    font-size: 0.75rem;
    color: var(--secondary-text);
  }

  .left-pane { flex: 0 0 auto; }
  .right-pane {
    flex: 1 1 0%;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    min-width: 0;
  }
  .notes-card {
    margin-top: 0.5rem;
    padding: 0.9rem 1.1rem;
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
    box-shadow: var(--elevation);
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .pro-tip-banner {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    padding: 0.6rem 0.85rem;
    background: linear-gradient(
      90deg,
      rgba(220, 38, 38, 0.25),
      rgba(251, 191, 36, 0.14)
    );
    border: 1px solid rgba(248, 113, 113, 0.45);
    border-radius: 10px;
  }

  .tip-badge {
    flex: 0 0 auto;
    padding: 0.2rem 0.55rem;
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.04em;
    color: #ffffff;
    background: linear-gradient(135deg, #dc2626, #f59e0b);
    border-radius: 999px;
    box-shadow: 0 0 12px rgba(220, 38, 38, 0.45);
  }

  .pro-tip-banner p {
    margin: 0;
    font-size: 0.85rem;
    line-height: 1.4;
    color: #fff7f8;
  }

  .footer-notes-list {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
  }

  .footer-note {
    display: flex;
    justify-content: flex-start;
    align-items: flex-start;
    gap: 0.45rem;
    font-size: 0.8rem;
    color: var(--secondary-text);
  }

  .note-star {
    flex: 0 0 auto;
    font-weight: 700;
    color: #fbbf24;
  }

  .footer-note p {
    margin: 0;
    line-height: 1.35;
  }
  .info-container {
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
    position: fixed;
    bottom: 1rem;
    right: 1rem;
    z-index: 100;
    transition: transform 0.2s ease;
  }

  .info-btn {
    background: none;
    border: none;
    font-size: 1.5rem;
    cursor: pointer;
    padding: 0.25rem;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.2s ease;
  }

  .info-container:hover {
    transform: scale(1.03);
  }

  .info-container:active {
    transform: scale(0.97);
  }

  .center-container {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 98vh;
    padding: 1rem;
  }

  .loading-card,
  .error-card {
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
    padding: 2rem;
    text-align: center;
    max-width: 400px;
    width: 100%;
  }

  .error-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
  }

  .error-card h2 {
    margin: 0 0 1rem 0;
    font-size: 1.25rem;
    font-weight: 600;
  }

  .error-card p {
    margin: 0 0 1.5rem 0;
    line-height: 1.5;
  }

  .retry-btn {
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    color: var(--primary-text);
    padding: 0.75rem 1.5rem;
    border-radius: var(--radius-md);
    cursor: pointer;
    font-size: 1rem;
    transition: background-color 0.2s ease;
  }

  .retry-btn:hover {
    background: color-mix(in srgb, var(--accent) 5%, var(--menu-bg));
  }

  .loading-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }

  .loading-card p {
    margin: 0;
    font-size: 1rem;
  }

  .spinner {
    width: 40px;
    height: 40px;
    border: 3px solid var(--border);
    border-top: 3px solid var(--accent);
    border-radius: 50%;
    animation: spin 1s linear infinite;
  }

  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }

  @media (max-width: 400px) {
    .container {
      flex-direction: column !important;
      width: 100% !important;
      max-width: 100vw !important;
      overflow-x: hidden !important;
}

.left-pane,
.right-pane {
  flex: 1 1 100% !important;
  width: 100% !important;
  max-width: 100% !important;
  min-width: 0 !important;
}

.center-container {
  padding: 0.5rem;
}

.loading-card,
.error-card {
  padding: 1.5rem;
 }
}
  .pet-table-header {
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: 14px;
    padding: 0.55rem 1rem;
    margin-top: 0.15rem;
    text-align: center;
    box-shadow: var(--elevation);
  }
  .pet-table-header h2 {
    display: inline-block;
    margin: 0;
    font-size: 1.1rem;
    font-weight: 700;
    letter-spacing: 0.02em;
    background: linear-gradient(90deg, #ff6b6b, #fff1f2, #fbbf24);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
  }
</style>
