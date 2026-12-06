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

  $: hasIgnoreSecretPets = selectedEggId === "infinity-egg";
      $: hatchingNote = `${
    settings?.timesDisplayMode === "range"
      ? "There is a 50% chance to hatch the pet before the range starts and 90% before it ends."
      : settings?.timesDisplayMode === "median"
        ? "There is a 50% chance to hatch the pet before or by the listed median time."
        : "There is a 63.2% chance to hatch the pet before or by the listed average (mean) time."
  }`;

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
      <h1>BGSI Odds Lab</h1>
    </div>
    <div class="container">
      <div class="left-pane">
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
        <StatsBar {stats} {debugStats} {eggsPerHatch} {hasIgnoreSecretPets} />

        <PetTable
          {stats}
          {eggsPerHatch}
          {selectedEggId}
          {selectedWorldId}
          bind:settings
               />

        <div class="notes-card">
          <div class="pro-tip-banner">
            <span class="tip-badge">💡 TIP</span>
            <p>
              For <strong>Shrine Blessing</strong> and <strong>Dreamer Blessing</strong>, enter your current <strong>shrine level (1–50 max)</strong> instead of the percentage.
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
    text-align: center;
    padding: 0.75rem 1rem;
    margin-bottom: 0.5rem;
    background: var(--menu-bg);
    border: 1.5px solid var(--border);
    border-radius: var(--radius-md);
  }
  .lab-header h1 {
    margin: 0;
    font-size: 1.35rem;
    background: linear-gradient(90deg, #c084fc, #38bdf8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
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
    background: rgba(18, 11, 41, 0.78);
    border: 1.5px solid rgba(168, 85, 247, 0.35);
    border-radius: var(--radius-md);
    box-shadow: 0 6px 24px rgba(0, 0, 0, 0.35);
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
      rgba(168, 85, 247, 0.22),
      rgba(56, 189, 248, 0.14)
    );
    border: 1px solid rgba(192, 132, 252, 0.45);
    border-radius: 10px;
  }

  .tip-badge {
    flex: 0 0 auto;
    padding: 0.2rem 0.55rem;
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.04em;
    color: #ffffff;
    background: linear-gradient(135deg, #a855f7, #38bdf8);
    border-radius: 999px;
    box-shadow: 0 0 12px rgba(168, 85, 247, 0.45);
  }

  .pro-tip-banner p {
    margin: 0;
    font-size: 0.85rem;
    line-height: 1.4;
    color: #f3e8ff;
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
    gap: 0.5rem;
    font-size: 0.8rem;
    color: var(--secondary-text);
  }

  .note-star {
    flex: 0 0 auto;
    min-width: 1.4rem;
    font-weight: 700;
    color: #c084fc;
  }

  .footer-note p {
    margin: 0;
    line-height: 1.35;
  }

    align-items: center;
    gap: 0.25rem;
    font-size: 0.85rem;
  }

  .footer-note p {
    margin: 0.25rem;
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

  @media (max-width: 950px) {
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
</style>
