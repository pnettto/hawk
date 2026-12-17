<script lang="ts">
  import { onMount, tick } from 'svelte'
  import { fade, fly } from 'svelte/transition'
  import { cubicOut } from 'svelte/easing'
  import {
    EXTENSION_ID,
    ensureServiceWorker,
    formatClock,
    phaseMs,
    pomodoroStore,
  } from '../../stores/pomodoro'
  import { logsStore } from '../../stores/logs'
  import { preferencesStore } from '../../stores/preferences'
  import { extensionState } from '../extensions/registry'

  let timer = $derived($pomodoroStore)
  let ext = $derived(extensionState($preferencesStore.extensions, EXTENSION_ID))
  // Break keeps the task around so the countdown still has a label.
  let active = $derived(ext.enabled && (timer.taskId !== null || timer.mode === 'break'))
  let left = $derived(timer.remainingMs)
  let progress = $derived.by(() => {
    const total = phaseMs(timer)
    return total ? Math.min(1, Math.max(0, 1 - left / total)) : 0
  })
  // The row is the truth for the text, so renaming a task updates the widget.
  let label = $derived(
    timer.taskId && timer.dateStr
      ? ($logsStore.byDate[timer.dateStr]?.tasks.find((t) => t.id === timer.taskId)?.text ??
          timer.taskText)
      : timer.taskText,
  )

  onMount(() => pomodoroStore.tick())

  let fullScreen = $state(false)
  let focusViewEl = $state<HTMLDivElement | null>(null)
  let expandButton = $state<HTMLButtonElement | null>(null)

  async function openFullScreen() {
    fullScreen = true
    await tick()
    focusViewEl?.focus({ preventScroll: true })
  }

  async function closeFullScreen() {
    if (!fullScreen) return
    fullScreen = false
    await tick()
    expandButton?.focus({ preventScroll: true })
  }

  function onWindowKeydown(e: KeyboardEvent) {
    if (!fullScreen || e.key !== 'Escape' || e.defaultPrevented) return
    e.preventDefault()
    void closeFullScreen()
  }

  // Stopping the timer or turning the extension off closes the focus view.
  $effect(() => {
    if (!active && fullScreen) fullScreen = false
  })

  // Keep the page underneath still while the focus view takes over.
  $effect(() => {
    if (!fullScreen) return
    const previous = document.body.style.overflow
    document.body.style.overflow = 'hidden'
    return () => {
      document.body.style.overflow = previous
    }
  })

  // Notifications live in the service worker, so keep it registered while the
  // extension is on. The extension can arrive from the server after mount.
  $effect(() => {
    if (ext.enabled) void ensureServiceWorker()
  })

  // Turning the extension off on this device stops the timer. Only react to
  // an actual on→off change: before preferences load (or on a device that
  // never enabled it) `ext.enabled` is already false and shouldn't cancel a
  // timer that's running elsewhere.
  let wasEnabled = false
  $effect(() => {
    if (ext.enabled) {
      wasEnabled = true
      return
    }
    if (wasEnabled && $pomodoroStore.taskId) pomodoroStore.stop()
    wasEnabled = false
  })

  // Background tabs throttle the one-second ticker, so also wake up exactly
  // when the block ends: that's what makes the notification timely.
  let endsAt = $derived(timer.running ? timer.endsAt : null)
  $effect(() => {
    if (endsAt === null) return
    const id = setTimeout(() => pomodoroStore.tick(), Math.max(0, endsAt - Date.now()) + 100)
    return () => clearTimeout(id)
  })

  // One ticker for the whole app: it runs whether or not the Journal is open.
  $effect(() => {
    if (!timer.running) return
    const id = setInterval(() => pomodoroStore.tick(), 1000)
    // Catch up immediately after the tab was asleep.
    const onVisible = () => {
      if (document.visibilityState !== 'visible') return
      pomodoroStore.tick()
      // Catch up on a removal/pause that landed while this tab was hidden.
      void pomodoroStore.loadFromServer()
    }
    document.addEventListener('visibilitychange', onVisible)
    return () => {
      clearInterval(id)
      document.removeEventListener('visibilitychange', onVisible)
    }
  })
</script>

{#snippet timerActions()}
  <button
    type="button"
    class="icon-btn ghost"
    title={timer.running ? 'Pause' : 'Resume'}
    aria-label={timer.running ? 'Pause timer' : 'Resume timer'}
    onclick={() => pomodoroStore.toggle()}
  >
    {#if timer.running}
      <svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><rect x="4" y="3" width="3" height="10" rx="1" /><rect x="9" y="3" width="3" height="10" rx="1" /></svg>
    {:else}
      <svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M5 3.2v9.6a.6.6 0 0 0 .9.5l7.2-4.8a.6.6 0 0 0 0-1L5.9 2.7a.6.6 0 0 0-.9.5z" /></svg>
    {/if}
  </button>
  <button
    type="button"
    class="icon-btn ghost"
    title={timer.mode === 'focus' ? 'Skip to break' : 'Skip break'}
    aria-label={timer.mode === 'focus' ? 'Skip to break' : 'Skip break'}
    onclick={() => pomodoroStore.skip()}
  >
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M3.5 4l6 4-6 4z" fill="currentColor" />
      <path d="M12 4v8" />
    </svg>
  </button>
{/snippet}

<svelte:window onkeydown={onWindowKeydown} />

{#if active}
  {#if fullScreen}
    <div
      class="focus-view"
      class:break={timer.mode === 'break'}
      class:paused={!timer.running}
      role="dialog"
      aria-modal="true"
      aria-label={timer.mode === 'focus' ? 'Focus timer' : 'Break timer'}
      tabindex="-1"
      bind:this={focusViewEl}
      in:fade={{ duration: 180 }}
      out:fade={{ duration: 140 }}
    >
      <button
        type="button"
        class="icon-btn ghost exit-btn"
        title="Exit full screen (Esc)"
        aria-label="Exit full screen"
        onclick={() => void closeFullScreen()}
      >
        <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M6 2v4H2M10 2v4h4M14 10h-4v4M2 10h4v4" />
        </svg>
      </button>
      <div class="focus-content">
        <span class="phase">{timer.mode === 'focus' ? 'Focus' : 'Break'}</span>
        <div class="ring big-ring" style={`--p: ${progress * 100}%`}>
          <span class="clock big-clock">{formatClock(left)}</span>
        </div>
        <span class="focus-task">{label || 'Step away'}</span>
        <div class="focus-actions">
          {@render timerActions()}
          <button
            type="button"
            class="icon-btn ghost"
            title="Stop timer"
            aria-label="Stop timer"
            onclick={() => pomodoroStore.stop()}
          >
            <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true">
              <path d="M4.5 4.5l7 7M11.5 4.5l-7 7" />
            </svg>
          </button>
        </div>
      </div>
    </div>
  {:else}
    <div
      class="pomodoro"
      class:break={timer.mode === 'break'}
      class:paused={!timer.running}
      role="group"
      aria-label={timer.mode === 'focus' ? 'Focus timer' : 'Break timer'}
      in:fly={{ y: 10, duration: 180, easing: cubicOut }}
    >
      <div class="ring" style={`--p: ${progress * 100}%`}>
        <span class="clock">{formatClock(left)}</span>
      </div>
      <div class="body">
        <span class="phase">
          {timer.mode === 'focus' ? 'Focus' : 'Break'}
        </span>
        <span class="task" title={label}>{label || 'Step away'}</span>
      </div>
      <div class="controls">
        {@render timerActions()}
        <button
          type="button"
          class="icon-btn ghost fullscreen-btn"
          bind:this={expandButton}
          title="Full screen"
          aria-label="Full screen timer"
          onclick={() => void openFullScreen()}
        >
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M6 2H2v4M10 2h4v4M14 10v4h-4M6 14H2v-4" />
          </svg>
        </button>
        <button
          type="button"
          class="icon-btn ghost"
          title="Stop timer"
          aria-label="Stop timer"
          onclick={() => pomodoroStore.stop()}
        >
          <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" aria-hidden="true">
            <path d="M4.5 4.5l7 7M11.5 4.5l-7 7" />
          </svg>
        </button>
      </div>
    </div>
  {/if}
{/if}

<style>
  .pomodoro {
    position: fixed;
    right: 1.5rem;
    bottom: calc(1.5rem + env(safe-area-inset-bottom, 0px));
    z-index: var(--z-popover);
    display: flex;
    align-items: center;
    gap: 0.7rem;
    max-width: min(24rem, calc(100vw - 2rem));
    padding: 0.5rem 0.6rem 0.5rem 0.55rem;
    border: 1px solid var(--line);
    border-radius: var(--r-md);
    background: var(--panel);
    box-shadow: var(--shadow-pop);
    font-family: var(--font-ui);
  }
  .pomodoro.paused { opacity: 0.8; }

  .focus-view {
    position: fixed;
    inset: 0;
    z-index: var(--z-overlay);
    display: grid;
    place-items: center;
    padding: 2rem;
    background: radial-gradient(
      circle at 50% 48%,
      color-mix(in srgb, var(--accent) 10%, var(--bg)) 0%,
      var(--bg) 62%
    );
    color: var(--text);
    font-family: var(--font-ui);
    outline: none;
  }
  .focus-view.paused .focus-content { opacity: 0.72; }
  .focus-view .exit-btn {
    position: absolute;
    top: calc(1rem + env(safe-area-inset-top, 0px));
    right: calc(1rem + env(safe-area-inset-right, 0px));
    width: 36px;
    height: 36px;
    color: var(--muted);
  }
  .focus-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
    max-width: min(40rem, 100%);
    text-align: center;
    transition: opacity var(--dur-base) var(--ease-out);
  }
  .focus-content .phase {
    font-size: 0.8rem;
    letter-spacing: 0.22em;
  }
  .big-ring {
    width: clamp(17rem, 50vmin, 25rem);
    height: clamp(17rem, 50vmin, 25rem);
    background: none;
  }
  .big-ring::before { display: none; }
  .big-ring::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: 50%;
    background: conic-gradient(
      var(--accent) var(--p),
      color-mix(in srgb, var(--glass) 55%, transparent) 0
    );
    -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 9px), #000 calc(100% - 8px));
    mask: radial-gradient(farthest-side, transparent calc(100% - 9px), #000 calc(100% - 8px));
  }
  .focus-view.break .big-ring::after {
    background: conic-gradient(
      color-mix(in srgb, var(--accent) 55%, var(--muted)) var(--p),
      color-mix(in srgb, var(--glass) 55%, transparent) 0
    );
  }
  .big-clock {
    position: relative;
    z-index: 1;
    font-size: clamp(3.25rem, 14vmin, 6.25rem);
    font-weight: 300;
    line-height: 1;
    letter-spacing: -0.03em;
    font-variant-numeric: tabular-nums;
  }
  .focus-task {
    max-width: 100%;
    font-size: clamp(1.15rem, 2.8vmin, 1.5rem);
    line-height: 1.4;
    color: var(--muted);
    overflow-wrap: anywhere;
  }
  .focus-actions {
    display: flex;
    align-items: center;
    gap: 0.35rem;
    margin-top: 0.25rem;
  }
  .focus-actions :global(.icon-btn.ghost) {
    width: 40px;
    height: 40px;
    border: 0;
    border-radius: var(--r-sm);
    background: none;
    color: var(--muted);
  }
  .focus-actions :global(.icon-btn.ghost svg) {
    width: 18px;
    height: 18px;
  }
  .focus-actions :global(.icon-btn.ghost:hover) {
    background: none;
    color: var(--accent);
  }

  .ring {
    --p: 0%;
    position: relative;
    flex-shrink: 0;
    width: 2.6rem;
    height: 2.6rem;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: conic-gradient(
      var(--accent) var(--p),
      color-mix(in srgb, var(--glass) 70%, transparent) 0
    );
    transition: none;
  }
  /* Punch out the middle so the conic gradient reads as a ring. */
  .ring::before {
    content: '';
    position: absolute;
    inset: 3px;
    border-radius: 50%;
    background: var(--panel);
  }
  .clock {
    position: relative;
    font-size: 0.7rem;
    font-variant-numeric: tabular-nums;
    letter-spacing: 0.02em;
    color: var(--text);
  }
  .break .ring {
    background: conic-gradient(
      color-mix(in srgb, var(--accent) 55%, var(--muted)) var(--p),
      color-mix(in srgb, var(--glass) 70%, transparent) 0
    );
  }

  .body {
    display: flex;
    flex-direction: column;
    gap: 0.1rem;
    min-width: 0;
    flex: 1;
  }
  .phase {
    font-size: 0.6rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent);
  }
  .break .phase { color: var(--muted); opacity: 0.75; }
  .task {
    font-size: 0.85rem;
    color: var(--text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .controls {
    display: flex;
    align-items: center;
    gap: 0.1rem;
  }
  .controls :global(.icon-btn.ghost) { color: var(--muted); }
  .controls :global(.icon-btn.ghost:hover) { color: var(--text); }

  @media (max-width: 600px) {
    .pomodoro {
      right: 0.75rem;
      left: 0.75rem;
      bottom: calc(0.75rem + env(safe-area-inset-bottom, 0px));
      max-width: none;
    }
  }
</style>
