<script lang="ts">
  import { onMount } from 'svelte'
  import { relaunch } from '@tauri-apps/plugin-process'
  import { getVersion } from '@tauri-apps/api/app'
  import type { DownloadEvent, Update } from '@tauri-apps/plugin-updater'
  import { player } from '../stores/player.svelte'
  import { api } from '../api'
  import { initAnalytics } from '../analytics'

  let {
    update = null,
    onCheck = null,
  }: {
    update: Update | null
    onCheck: (() => Promise<void>) | null
  } = $props()

  let discordPresence = $state(true)
  let analyticsEnabled = $state(true)
  let toggling = $state(false)
  let togglingAnalytics = $state(false)
  let appVersion = $state('')
  let installing = $state(false)
  let checking = $state(false)
  let checkError = $state(false)
  let downloadPercent = $state(0)
  let scrobbleEnabled = $state(false)
  let listenbrainzToken = $state('')
  let togglingScrobble = $state(false)

  onMount(async () => {
    const [settings, version] = await Promise.all([
      api.invoke('settings:get') as Promise<{
        discordPresence: boolean
        analytics: boolean
        scrobble: boolean
        listenbrainzToken: string
      }>,
      getVersion(),
    ])
    discordPresence = settings.discordPresence ?? true
    analyticsEnabled = settings.analytics ?? true
    scrobbleEnabled = settings.scrobble ?? false
    listenbrainzToken = settings.listenbrainzToken ?? ''
    appVersion = version
  })

  async function toggleDiscord() {
    if (toggling) return
    toggling = true
    discordPresence = !discordPresence

    // Fire-and-forget: Discord IPC runs in Rust background thread
    api.invoke('settings:set-discord-presence', discordPresence).then(() => {
      if (discordPresence && player.currentSong) {
        const song = player.currentSong
        api.invoke('discord:update-presence', {
          title: song.title,
          artist: song.artist,
          album: song.album,
          isPlaying: player.isPlaying,
          duration: player.duration || song.duration,
          currentTime: player.currentTime,
        }).catch(() => {})
      }
      toggling = false
    }).catch(() => {
      toggling = false
    })
  }

  async function toggleAnalytics() {
    if (togglingAnalytics) return
    togglingAnalytics = true
    const next = !analyticsEnabled
    try {
      await api.invoke('settings:set-analytics', next)
      analyticsEnabled = next
      await initAnalytics(next)
    } catch {
      // Keep the previous state when persisting fails.
    } finally {
      togglingAnalytics = false
    }
  }

  async function toggleScrobble() {
    if (togglingScrobble) return
    togglingScrobble = true
    const next = !scrobbleEnabled
    try {
      await api.invoke('settings:set-scrobble', next)
      scrobbleEnabled = next
    } catch {
      // Keep the previous state when persisting fails.
    } finally {
      togglingScrobble = false
    }
  }

  function saveListenbrainzToken() {
    const token = listenbrainzToken.trim()
    if (token) {
      listenbrainzToken = token
    }
    api.invoke('settings:set-listenbrainz-token', token).catch(() => {})
  }

  async function checkNow() {
    if (checking || installing) return
    checkError = false
    checking = true
    try {
      await onCheck?.()
    } catch {
      checkError = true
    } finally {
      checking = false
    }
  }

  async function installUpdate() {
    if (!update || installing) return
    installing = true
    downloadPercent = 0

    let received = 0
    let totalBytes: number | undefined = undefined

    // Track downloaded bytes; `contentLength` may be unknown on some servers,
    // in which case progress stays unchanged until the download finishes.
    function onChunk(chunkLength: number, contentLength?: number) {
      received += chunkLength
      if (contentLength && contentLength > 0) {
        downloadPercent = Math.round((received / contentLength) * 100)
      }
    }

    try {
      // Two-step pattern: download with progress, then install.
      // NOTE: @tauri-apps/plugin-updater v2.10.1 delivers progress as
      // `DownloadEvent`s and `install()` takes no arguments; `onChunk` adapts it.
      await update.download((event: DownloadEvent) => {
        if (event.event === 'Started') {
          received = 0
          totalBytes = event.data.contentLength
          downloadPercent = 0
        } else if (event.event === 'Progress') {
          onChunk(event.data.chunkLength, totalBytes)
        }
      })
      await update.install()
      await relaunch()
    } catch {
      installing = false
    }
  }
</script>

<div class="settings-view">
  <div class="header">
    <h1>Settings</h1>
  </div>

  <div class="section">
    <p class="section-title">Updates</p>

    <div class="setting-row" class:loading={installing || checking}>
      <div class="setting-info">
        {#if installing}
          <span class="setting-label">Downloading update…</span>
          <span class="setting-desc">The app will restart automatically when finished</span>
          <div
            class="progress-track"
            role="progressbar"
            aria-label="Download progress"
            aria-valuemin={0}
            aria-valuemax={100}
            aria-valuenow={downloadPercent}
          >
            <div class="progress-fill" style="width: {downloadPercent}%"></div>
          </div>
        {:else if checking}
          <span class="setting-label">Checking for updates…</span>
          <span class="setting-desc">Current version: v{appVersion}</span>
        {:else if update}
          <span class="setting-label">Update available: <strong>v{update.version}</strong></span>
          <span class="setting-desc">Current version: v{appVersion}</span>
        {:else if checkError}
          <span class="setting-label">Couldn't check for updates</span>
          <span class="setting-desc">Make sure you're online, then try again</span>
        {:else}
          <span class="setting-label">lokamusic is up to date</span>
          <span class="setting-desc">{appVersion ? `v${appVersion}` : ''}</span>
        {/if}
      </div>
      {#if checking}
        <span class="spinner" aria-label="Working…"></span>
      {:else if installing}
        <span class="setting-desc" aria-live="polite">{downloadPercent}%</span>
      {:else if update}
        <button class="install-btn" onclick={installUpdate}>
          Install
        </button>
      {:else}
        <button class="check-btn" onclick={checkNow}>
          {checkError ? 'Try again' : 'Check for updates'}
        </button>
      {/if}
    </div>
  </div>

  <div class="section">
    <p class="section-title">Integrations</p>

    <div class="setting-row" class:loading={toggling}>
      <div class="setting-info">
        <span class="setting-label">Discord Rich Presence</span>
        <span class="setting-desc">Show the song currently playing on Discord</span>
      </div>
      {#if toggling}
        <span class="spinner" aria-label="Loading…"></span>
      {:else}
        <button
          class="toggle"
          class:on={discordPresence}
          onclick={toggleDiscord}
          aria-label="Toggle Discord Rich Presence"
        >
          <span class="thumb"></span>
        </button>
      {/if}
    </div>

    <div class="setting-row scrobble-row" class:loading={togglingScrobble}>
      <div class="setting-info">
        <span class="setting-label">ListenBrainz scrobbling</span>
        <span class="setting-desc">
          Send your listening history to ListenBrainz, the open-source alternative to Last.fm.
          Get a free token at
          <a href="https://listenbrainz.org/profile/" target="_blank" rel="noreferrer">listenbrainz.org</a>.
        </span>
        <input
          class="token-input"
          type="password"
          placeholder="Paste your ListenBrainz user token"
          bind:value={listenbrainzToken}
          onblur={saveListenbrainzToken}
          onkeydown={(e) => { if (e.key === 'Enter') (e.currentTarget as HTMLInputElement).blur() }}
          spellcheck="false"
          autocomplete="off"
          aria-label="ListenBrainz user token"
        />
      </div>
      {#if togglingScrobble}
        <span class="spinner" aria-label="Loading…"></span>
      {:else}
        <button
          class="toggle"
          class:on={scrobbleEnabled}
          onclick={toggleScrobble}
          aria-label="Toggle ListenBrainz scrobbling"
        >
          <span class="thumb"></span>
        </button>
      {/if}
    </div>
  </div>

  <div class="section">
    <p class="section-title">Privacy</p>

    <div class="setting-row" class:loading={togglingAnalytics}>
      <div class="setting-info">
        <span class="setting-label">Anonymous usage analytics</span>
        <span class="setting-desc">Share anonymous app usage events. No personal data or listening history is sent.</span>
      </div>
      {#if togglingAnalytics}
        <span class="spinner" aria-label="Saving…"></span>
      {:else}
        <button
          class="toggle"
          class:on={analyticsEnabled}
          onclick={toggleAnalytics}
          aria-label="Toggle anonymous usage analytics"
        >
          <span class="thumb"></span>
        </button>
      {/if}
    </div>
  </div>
</div>

<style>
  .settings-view {
    display: flex;
    flex-direction: column;
    height: 100%;
    overflow-y: auto;
    padding: 40px 48px;
  }

  .header {
    margin-bottom: 40px;
  }

  .section + .section {
    margin-top: 32px;
  }

  h1 {
    font-size: 24px;
    font-weight: 600;
    letter-spacing: -0.02em;
    color: var(--on-surface);
    margin: 0;
  }

  .section {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .section-title {
    font-size: 11px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--outline);
    margin: 0 0 12px;
  }

  .setting-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 16px 20px;
    background: var(--surface-container);
    border-radius: var(--radius-lg);
    gap: 24px;
  }

  .setting-info {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .setting-label {
    font-size: 14px;
    font-weight: 500;
    color: var(--on-surface);
  }

  .setting-desc {
    font-size: 12px;
    color: var(--outline);
  }

  .setting-desc a {
    color: var(--primary);
  }

  .token-input {
    margin-top: 8px;
    width: 100%;
    max-width: 320px;
    padding: 8px 12px;
    border-radius: var(--radius);
    background: var(--surface-container-highest);
    color: var(--on-surface);
    font-size: 12px;
    font-family: inherit;
    border: 1px solid transparent;
  }

  .token-input::placeholder { color: var(--outline); }

  .token-input:focus {
    outline: none;
    border-color: var(--primary);
  }

  .toggle {
    position: relative;
    width: 44px;
    height: 24px;
    border-radius: 999px;
    background: var(--surface-container-highest);
    transition: background 0.2s;
    flex-shrink: 0;
  }

  .toggle.on {
    background: var(--primary);
  }

  .thumb {
    position: absolute;
    top: 3px;
    left: 3px;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--outline);
    transition: transform 0.2s, background 0.2s;
  }

  .toggle.on .thumb {
    transform: translateX(20px);
    background: var(--on-primary);
  }

  .setting-row.loading {
    background: linear-gradient(
      90deg,
      var(--surface-container) 0%,
      var(--surface-container-high, color-mix(in srgb, var(--surface-container) 60%, var(--on-surface) 40%)) 50%,
      var(--surface-container) 100%
    );
    background-size: 200% 100%;
    animation: shimmer 1.4s ease-in-out infinite;
  }

  @keyframes shimmer {
    0%   { background-position: 200% 0; }
    100% { background-position: -200% 0; }
  }

  .spinner {
    flex-shrink: 0;
    width: 20px;
    height: 20px;
    border-radius: 50%;
    border: 2px solid var(--outline);
    border-top-color: var(--primary);
    animation: spin 0.7s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .progress-track {
    margin-top: 8px;
    width: 100%;
    max-width: 240px;
    height: 4px;
    border-radius: var(--radius-sm);
    background: var(--surface-container-highest);
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    width: 0%;
    border-radius: inherit;
    background: var(--primary);
    transition: width 0.15s ease;
  }

  .install-btn {
    flex-shrink: 0;
    padding: 7px 16px;
    border-radius: var(--radius-lg);
    background: var(--primary);
    color: var(--on-primary);
    font-size: 13px;
    font-weight: 500;
    transition: opacity 0.15s;
  }

  .install-btn:hover { opacity: 0.85; }

  .check-btn {
    flex-shrink: 0;
    padding: 7px 16px;
    border-radius: var(--radius-lg);
    background: var(--surface-container-highest);
    color: var(--on-surface);
    font-size: 13px;
    font-weight: 500;
    transition: opacity 0.15s;
  }

  .check-btn:hover { opacity: 0.85; }
</style>
