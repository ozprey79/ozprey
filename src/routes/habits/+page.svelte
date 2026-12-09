<script>
  import { onMount } from 'svelte';

  const STORAGE_KEY = 'habit-sheet-v1';
  const START = new Date(2026, 11, 10);
  const END = new Date(2027, 11, 31);
  const START_KEY = '2026-12-10';
  const MONTH_NAMES = ['jan', 'feb', 'mar', 'apr', 'may', 'jun', 'jul', 'aug', 'sep', 'oct', 'nov', 'dec'];
  const DAY_SLOTS = Array.from({ length: 31 }, (_, index) => index + 1);
  const MONTHS = Array.from({ length: 13 }, (_, index) => {
    const date = new Date(2026, 11 + index, 1);
    return { year: date.getFullYear(), month: date.getMonth() };
  });
  const DEFAULT_STATE = {
    habits: [
      { id: 'gym', name: 'Gym', target: 5 },
      { id: 'psc', name: 'PSC study', target: 6 },
      { id: 'jp', name: 'Japanese sentence', target: 7 },
      { id: 'film', name: 'Film work', target: 4 }
    ],
    log: {},
    sel: 'gym'
  };

  let state = $state(copyDefaults());
  let todayKey = $state('');
  let editing = $state(false);
  let selectedHabit = $derived(state.habits.find((habit) => habit.id === state.sel) ?? null);

  function copyDefaults() {
    return {
      habits: DEFAULT_STATE.habits.map((habit) => ({ ...habit })),
      log: {},
      sel: DEFAULT_STATE.sel
    };
  }

  function normalizeState(value) {
    if (!value || !Array.isArray(value.habits) || !value.log || typeof value.log !== 'object') {
      return copyDefaults();
    }

    const seen = new Set();
    const habits = value.habits
      .filter((habit) => habit && typeof habit.id === 'string' && typeof habit.name === 'string')
      .slice(0, 8)
      .filter((habit) => {
        if (!habit.id || seen.has(habit.id)) return false;
        seen.add(habit.id);
        return true;
      })
      .map((habit) => ({
        id: habit.id,
        name: habit.name.trim() || 'Habit',
        target: Math.min(7, Math.max(1, Number.parseInt(habit.target, 10) || 1))
      }));

    const log = Object.fromEntries(
      Object.entries(value.log)
        .filter(([date, ids]) => /^\d{4}-\d{2}-\d{2}$/.test(date) && Array.isArray(ids))
        .map(([date, ids]) => [date, ids.filter((id) => typeof id === 'string')])
    );
    const selected = habits.some((habit) => habit.id === value.sel) ? value.sel : (habits[0]?.id ?? '');

    return { habits, log, sel: selected };
  }

  onMount(() => {
    todayKey = localDateKey(new Date());
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) state = normalizeState(JSON.parse(saved));
    } catch {
      state = copyDefaults();
    }
  });

  function localDateKey(date) {
    return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`;
  }

  function dateKey(year, month, day) {
    return `${year}-${pad(month + 1)}-${pad(day)}`;
  }

  function pad(value) {
    return String(value).padStart(2, '0');
  }

  function save() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch {
      // Keep the tracker usable when browser storage is unavailable.
    }
  }

  function isDone(key, habitId) {
    return (state.log[key] ?? []).includes(habitId);
  }

  function toggleDay(key, habitId) {
    const logged = [...(state.log[key] ?? [])];
    const index = logged.indexOf(habitId);
    if (index === -1) logged.push(habitId);
    else logged.splice(index, 1);
    state.log[key] = logged;
    save();
  }

  function habitTotal(habit) {
    let count = 0;
    for (const [key, ids] of Object.entries(state.log)) {
      if (!ids.includes(habit.id) || key < START_KEY || key > '2027-12-31') continue;
      count += 1;
    }
    return count;
  }

  function weekTotal(habit) {
    if (!todayKey) return 0;
    const today = new Date(`${todayKey}T00:00:00`);
    const mondayOffset = (today.getDay() + 6) % 7;
    let count = 0;

    for (let offset = 0; offset <= mondayOffset; offset += 1) {
      const date = new Date(today);
      date.setDate(today.getDate() - offset);
      if (isDone(localDateKey(date), habit.id)) count += 1;
    }

    return count;
  }

  function summary(habit) {
    if (!todayKey || todayKey < START_KEY) return 'Starts Dec 10';
    return `${habitTotal(habit)} done · ${weekTotal(habit)} of ${habit.target} this week`;
  }

  function monthLabel(month, index) {
    const year = index === 0 || month.month === 0 ? ` ’${String(month.year).slice(-2)}` : '';
    return `${MONTH_NAMES[month.month]}${year}`;
  }

  function formatDate(year, month, day) {
    return `${day} ${MONTH_NAMES[month]} ${year}`;
  }

  function chooseHabit(event) {
    state.sel = event.currentTarget.value;
    save();
  }

  function addHabit() {
    if (state.habits.length >= 8) return;
    const id = `h${Date.now().toString(36)}`;
    state.habits.push({ id, name: 'New habit', target: 5 });
    state.sel = id;
    save();
  }

  function removeHabit(id) {
    state.habits = state.habits.filter((habit) => habit.id !== id);
    if (state.sel === id) state.sel = state.habits[0]?.id ?? '';
    save();
  }

  function updateHabit(id, field, event) {
    const habit = state.habits.find((item) => item.id === id);
    if (!habit) return;
    if (field === 'name') habit.name = event.currentTarget.value.trim() || 'Habit';
    else habit.target = Math.min(7, Math.max(1, Number.parseInt(event.currentTarget.value, 10) || 1));
    save();
  }
</script>

<svelte:head>
  <title>Habits — Ozprey</title>
  <meta name="description" content="A year of daily habit tracking, drawn as a simple dot sheet." />
</svelte:head>

{#snippet dotGrid(habit, printMode)}
  <div class="chart" role="group" aria-label="Daily habit calendar">
    {#each MONTHS as month, monthIndex}
      <div class="month-column" role="group" aria-label={`${MONTH_NAMES[month.month]} ${month.year}`}>
        <div class="dots">
          {#each DAY_SLOTS as day}
            {@const date = new Date(month.year, month.month, day)}
            {@const key = dateKey(month.year, month.month, day)}
            {@const valid = day <= new Date(month.year, month.month + 1, 0).getDate() && date >= START && date <= END}
            {#if !valid}
              <i class="sp" aria-hidden="true"></i>
            {:else if printMode}
              <span class="dot" aria-hidden="true"><b></b></span>
            {:else}
              {@const completed = isDone(key, habit.id)}
              <button
                class="dot"
                class:completed
                class:today={key === todayKey}
                type="button"
                data-date={key}
                aria-pressed={completed}
                aria-label={`${habit.name}, ${formatDate(month.year, month.month, day)}`}
                disabled={Boolean(todayKey) && key > todayKey}
                onclick={() => toggleDay(key, habit.id)}
              ><b></b></button>
            {/if}
          {/each}
        </div>
        <span class="month-label" aria-hidden="true">{monthLabel(month, monthIndex)}</span>
      </div>
    {/each}
  </div>
{/snippet}

<main class="habits-page">
  <section class="panel" aria-labelledby="habits-title">
    <header class="heading">
      <p class="eyebrow">OZPREY / DAILY PRACTICE</p>
      <h1 id="habits-title">
        <label class="sr-only" for="habit-select">Choose a habit</label>
        <select id="habit-select" value={state.sel} onchange={chooseHabit} aria-label="Choose a habit">
          {#each state.habits as habit (habit.id)}
            <option value={habit.id}>{habit.name}</option>
          {/each}
        </select>
      </h1>
      <p class="date-range">10 DEC 2026 <span aria-hidden="true">—</span> 31 DEC 2027</p>
    </header>

    {#if selectedHabit}
      <p class="stat" aria-live="polite">{summary(selectedHabit)}</p>
      <div class="chart-scroll">{@render dotGrid(selectedHabit, false)}</div>
    {:else}
      <p class="empty-note">No habits yet. Open the editor to add one.</p>
    {/if}

    <footer class="footer">
      <button class="link-button" type="button" aria-expanded={editing} onclick={() => (editing = !editing)}>
        {editing ? 'close editor' : 'edit habits'}
      </button>
      <span class="legend" aria-label="Legend: open, done, today">
        <i></i> open <i class="filled"></i> done <i class="today-mark"></i> today
      </span>
    </footer>

    {#if editing}
      <section class="editor" aria-label="Edit habits">
        {#each state.habits as habit (habit.id)}
          <div class="habit-row">
            <label class="sr-only" for={`name-${habit.id}`}>Habit name</label>
            <input
              id={`name-${habit.id}`}
              type="text"
              value={habit.name}
              maxlength="48"
              onchange={(event) => updateHabit(habit.id, 'name', event)}
            />
            <label class="sr-only" for={`target-${habit.id}`}>Days per week</label>
            <input
              id={`target-${habit.id}`}
              class="target-input"
              type="number"
              min="1"
              max="7"
              value={habit.target}
              onchange={(event) => updateHabit(habit.id, 'target', event)}
            />
            <span class="week-label">a week</span>
            <button class="link-button remove-button" type="button" onclick={() => removeHabit(habit.id)}>remove</button>
          </div>
        {/each}
        {#if state.habits.length < 8}
          <div class="habit-row add-row">
            <button class="link-button" type="button" onclick={addHabit}>add habit</button>
          </div>
        {/if}
      </section>
    {/if}
  </section>

  <div class="print-sheets" aria-hidden="true">
    {#each state.habits as habit (habit.id)}
      <section class="print-page">
        <h2>{habit.name}</h2>
        <p class="print-stat">Dec 10, 2026 to Dec 31, 2027 · {habit.target} days a week</p>
        {@render dotGrid(habit, true)}
      </section>
    {/each}
  </div>
</main>

<style>
  .habits-page {
    --sheet-bg: #181818;
    --sheet-ink: #efe5da;
    --sheet-accent: #01cbc8;
    --sheet-dim: #8f9b98;
    --sheet-line: color-mix(in srgb, var(--sheet-accent) 42%, transparent);
    --sheet-dot: color-mix(in srgb, var(--sheet-accent) 17%, transparent);
    --row-height: 18px;
    min-height: 100svh;
    padding: clamp(104px, 14vh, 160px) 5vw 140px;
    color: var(--sheet-ink);
    font-family: var(--bfont);
    background: radial-gradient(circle, var(--sheet-dot) 1px, transparent 1.6px) 0 0 / 30px 30px;
  }

  .panel {
    max-width: 1080px;
    margin: 0 auto;
    padding: clamp(22px, 4vw, 48px);
    border: 1px solid var(--sheet-line);
    background: rgba(24, 24, 24, .96);
  }

  .heading { border-bottom: 1px solid var(--sheet-accent); padding-bottom: 17px; }
  .eyebrow, .date-range, .stat, .legend, .link-button, .week-label, .print-stat {
    font-family: var(--bfont);
    text-transform: uppercase;
    letter-spacing: .075em;
  }
  .eyebrow { margin: 0 0 24px; color: var(--sheet-dim); font-size: 10px; }
  h1 { margin: 0; font: 400 clamp(56px, 10vw, 112px)/.95 var(--mfont); }
  h1 select {
    display: block;
    width: 100%;
    min-width: 0;
    max-width: 100%;
    margin: 0;
    padding: 0 44px 5px 0;
    appearance: none;
    -webkit-appearance: none;
    border: 0;
    border-radius: 0;
    color: var(--sheet-accent);
    background: transparent url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='10'%3E%3Cpath d='M1 1l7 7 7-7' fill='none' stroke='%2301CBC8' stroke-width='2'/%3E%3C/svg%3E") no-repeat right 5px center;
    font: 400 clamp(56px, 10vw, 112px)/.95 var(--mfont);
    text-transform: uppercase;
    letter-spacing: -.015em;
    cursor: pointer;
  }
  h1 option { color: var(--sheet-ink); background: var(--sheet-bg); font: 500 18px var(--bfont); }
  .date-range { margin: 14px 0 0; color: var(--sheet-dim); font-size: 10px; }
  .date-range span { margin: 0 8px; color: var(--sheet-accent); }
  .stat { margin: 22px 0 24px; color: var(--sheet-accent); font-size: 13px; font-weight: 700; }
  .chart-scroll { overflow-x: auto; overscroll-behavior-inline: contain; }
  .chart {
    display: grid;
    width: max(100%, 540px);
    grid-template-columns: repeat(13, minmax(30px, 1fr));
  }
  .month-column { display: flex; min-width: 0; flex-direction: column; align-items: center; }
  .dots {
    position: relative;
    width: 100%;
    padding: 8px 0;
    background: linear-gradient(var(--sheet-line), var(--sheet-line)) top center / 10px 2px no-repeat,
      linear-gradient(var(--sheet-line), var(--sheet-line)) bottom center / 10px 2px no-repeat;
  }
  .dots::before {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 50%;
    border-left: 1px dotted var(--sheet-line);
    content: '';
  }
  .dot, .sp {
    position: relative;
    display: grid;
    width: 100%;
    height: var(--row-height);
    margin: 0;
    padding: 0;
    place-items: center;
    border: 0;
    border-radius: 0;
    background: transparent;
  }
  .dot { cursor: pointer; -webkit-tap-highlight-color: transparent; }
  .dot b {
    display: block;
    width: 10px;
    height: 10px;
    border: 1px solid var(--sheet-line);
    border-radius: 50%;
    background: var(--sheet-bg);
    transition: background-color 120ms ease, border-color 120ms ease, box-shadow 120ms ease;
  }
  .dot.completed b { border-color: var(--sheet-accent); background: var(--sheet-accent); }
  .dot:not(:disabled):hover b { border-color: var(--sheet-accent); }
  .dot:disabled { cursor: default; }
  .dot:disabled b { opacity: .3; }
  .dot.today b { box-shadow: 0 0 0 2px var(--sheet-bg), 0 0 0 3.5px #ff2bc8; }
  .dot:focus-visible, .link-button:focus-visible, h1 select:focus-visible, input:focus-visible {
    outline: 2px solid var(--sheet-accent);
    outline-offset: 3px;
  }
  .month-label {
    margin-top: 12px;
    color: var(--sheet-accent);
    font: 700 11px/1 var(--bfont);
    letter-spacing: .05em;
    white-space: nowrap;
    writing-mode: vertical-rl;
    transform: rotate(180deg);
  }
  .footer { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; margin-top: 24px; }
  .link-button {
    display: inline-block;
    min-height: 28px;
    margin: 0;
    padding: 2px 0;
    border: 0;
    border-bottom: 1px solid var(--sheet-accent);
    border-radius: 0;
    color: var(--sheet-accent);
    background: transparent;
    font-size: 11px;
    font-weight: 700;
    cursor: pointer;
  }
  .legend { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; color: var(--sheet-accent); font-size: 10px; }
  .legend i { display: inline-block; width: 10px; height: 10px; border: 1px solid var(--sheet-line); border-radius: 50%; }
  .legend .filled { margin-left: 8px; border-color: var(--sheet-accent); background: var(--sheet-accent); }
  .legend .today-mark { margin-left: 8px; border-color: #ff2bc8; }
  .editor { margin-top: 22px; }
  .habit-row { display: flex; align-items: center; gap: 10px; margin: 10px 0; }
  .habit-row input {
    min-width: 0;
    min-height: 38px;
    margin: 0;
    padding: 6px 2px;
    border: 0;
    border-bottom: 1px solid var(--sheet-line);
    border-radius: 0;
    color: var(--sheet-ink);
    background: transparent;
    font: 500 14px var(--bfont);
  }
  .habit-row input[type='text'] { flex: 1; }
  .habit-row .target-input { width: 58px; text-align: center; }
  .week-label { color: var(--sheet-dim); font-size: 9px; white-space: nowrap; }
  .remove-button { margin-left: 10px; }
  .empty-note { margin: 24px 0; color: var(--sheet-dim); }
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    clip-path: inset(50%);
  }
  .print-sheets { display: none; }

  @page { size: A4 landscape; margin: 10mm; }
  @media (max-width: 600px) {
    .habits-page { padding: 100px 14px 130px; }
    .panel { padding: 20px 16px; }
    .eyebrow { margin-bottom: 20px; }
    .footer { align-items: flex-start; }
    .habit-row { gap: 7px; }
    .week-label { font-size: 8px; }
    .remove-button { margin-left: 2px; }
  }
  @media (prefers-reduced-motion: reduce) {
    .dot b { transition: none; }
  }
  @media print {
    :global(:root) { color-scheme: light; }
    :global(body) { background: #fff !important; }
    .habits-page { min-height: 0; padding: 0; color: #000; background: #fff; }
    .panel { display: none; }
    .print-sheets { display: block; }
    .print-page { break-after: page; page-break-after: always; }
    .print-page:last-child { break-after: auto; page-break-after: auto; }
    .print-page h2 { margin: 0; padding-bottom: 3mm; border-bottom: .3mm solid #000; color: #000; font: 400 34px/1 var(--mfont); text-transform: uppercase; }
    .print-stat { margin: 3mm 0 4mm; color: #444; font-size: 9pt; }
    .chart { width: 100%; min-width: 0; }
    .month-label { color: #000; }
    .dots { padding: 2mm 0; background: linear-gradient(#000, #000) top center / 10px .3mm no-repeat, linear-gradient(#000, #000) bottom center / 10px .3mm no-repeat; }
    .dots::before { border-left: .3mm dotted #000; }
    .dot, .sp { height: 4.5mm; }
    .dot b { width: 3.4mm; height: 3.4mm; border: .3mm solid #000; background: #fff; }
    .dot.today b { box-shadow: none; }
  }
</style>


