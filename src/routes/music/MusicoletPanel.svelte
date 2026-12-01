<script>
	import MinimalSelect from '../movies/MinimalSelect.svelte';
	import DirectorChart from '../movies/DirectorChart.svelte';
	import { reveal, drawRules } from '../movies/reveal.js';
	import { releaseBins, topTen, trackValue } from '$lib/music_data/chartData.js';
	let { data } = $props();
	let chartMode = $state('decades');
	let decade = $state(null);
	let selectedYear = $state(null);
	let group = $state('composer');
	let metric = $state('plays');
	let showNames = $state(false);
	let selectedName = $state('');
	const groups = { composer: 'Composers', artist: 'Artists', album: 'Albums', track: 'Tracks' };
	const number = new Intl.NumberFormat('en-IN');
	const count = value => number.format(Math.round(value));
	const shortName = name => name.replace(/\s*\((?:original\s+)?(?:motion\s+picture\s+)?(?:soundtrack|score)\)/gi, '').trim() || name;
	function duration(ms) {
		const minutes = Math.round(ms / 60000);
		if (ms > 0 && !minutes) return '<1m';
		const hours = Math.floor(minutes / 60);
		return hours ? `${count(hours)}h ${minutes % 60}m` : `${minutes}m`;
	}
	const format = $derived(metric === 'time' ? duration : count);
	const unit = $derived(metric === 'time' ? 'estimated listening time' : metric);
	const level = $derived(chartMode === 'years' || decade !== null ? 'years' : 'decades');
	const bins = $derived(releaseBins(data.tracks, { level, decade, metric }));
	const peak = $derived(Math.max(1, ...bins.map(([, value]) => value)));
	const missingYears = $derived(data.tracks.filter(track => track.year === null).length);
	const scopedTracks = $derived(data.tracks.filter(track =>
		(selectedYear !== null ? track.year === selectedYear : decade !== null ? track.year !== null && track.year >= decade && track.year < decade + 10 : true)));
	const rankings = $derived(topTen(scopedTracks, group, metric));
	const rankingNodes = $derived(rankings.map(([name, count]) => ({ name, count })));
	const selectedRanking = $derived(rankings.find(([name]) => name === selectedName));
	const scope = $derived(selectedYear !== null ? String(selectedYear) : decade !== null ? `${decade}s` : 'All releases');
	const total = $derived(scopedTracks.reduce((sum, track) => sum + trackValue(track, metric), 0));
	const missingDuration = $derived(scopedTracks.filter(track => !track.durationMs).reduce((sum, track) => sum + track.plays, 0));
	function selectBin(year) {
		if (level === 'decades') { decade = year; selectedYear = null; }
		else selectedYear = selectedYear === year ? null : year;
	}
	function resetYears() { decade = null; selectedYear = null; }
</script>

<div class="movie-panel musicolet-panel" aria-label="Release years and top ten music">
	<section class="release-section" aria-labelledby="music-years-heading">
		<header class="heading" use:drawRules>
			<h2 id="music-years-heading" use:reveal>{decade !== null ? `${decade}s by year` : level === 'decades' ? 'Release decades' : 'Release years'}</h2>
			<MinimalSelect label="Music release chart view" bind:value={chartMode} onchange={resetYears}><option value="decades">Decades</option><option value="years">Years</option></MinimalSelect>
		</header>
		<div class="chart-controls">
			{#if decade !== null || selectedYear !== null}<button class="back" onclick={resetYears}>{chartMode === 'decades' ? 'All decades' : 'All years'}</button>{/if}
			<label>Measure <MinimalSelect label="Music chart measure" bind:value={metric}><option value="plays">Plays</option><option value="tracks">Tracks</option><option value="time">Estimated time</option></MinimalSelect></label>
		</div>
		<p class="chart-caption">{level === 'decades' ? 'Select a decade to explore its years.' : 'Select a year to explore its top 10.'}</p>
		{#if bins.length}
			<div class="decades" style:--columns={bins.length} style:--column-width={metric === 'time' ? '80px' : '48px'} role="group" aria-label={`Music by release ${level}`}>
				{#each bins as [year, value] (year)}
					<button class="column" class:muted={selectedYear !== null && selectedYear !== year} class:selected={selectedYear === year}
						aria-pressed={selectedYear === year} aria-label={`${year}${level === 'decades' ? 's' : ''}: ${format(value)} ${unit}`} onclick={() => selectBin(year)}>
						<span class="plot"><span class="stem" class:empty={value === 0} style:height={`${100 * value / peak}%`}>
							{#if value > 0}<svg class="bar-fill" width="100%" height="100%" aria-hidden="true"><rect width="50%" height="100%" fill="currentColor" /></svg>{/if}
							<span class="value">{format(value)}</span>
						</span></span>
						<span class="tick">{year}{level === 'decades' ? 's' : ''}</span>
					</button>
				{/each}
			</div>
		{:else}<p class="empty">No release years recorded in this library.</p>{/if}
		<footer class="chart-note">Musicolet · song release years.{#if missingYears} {count(missingYears)} tracks have no year tag; they remain in the overall top 10.{/if}</footer>
	</section>

	<section class="ranking-section" aria-labelledby="music-top-heading">
		<header class="heading" use:drawRules>
			<h2 id="music-top-heading" use:reveal>Top 10</h2>
			<div class="ranking-controls">
				<button class="names-toggle" type="button" aria-label={showNames ? 'Hide music names' : 'Show music names'} title={showNames ? 'Hide music names' : 'Show music names'} aria-pressed={showNames} onclick={() => showNames = !showNames}>
					<svg viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.5">
						<path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12Z" /><circle cx="12" cy="12" r="3" />
						{#if !showNames}<path d="m3 3 18 18" />{/if}
					</svg>
				</button>
				<MinimalSelect label="Group music top ten" bind:value={group}>{#each Object.entries(groups) as [value, name]}<option {value}>{name}</option>{/each}</MinimalSelect>
			</div>
		</header>
		<div class="ranking-summary" aria-live="polite"><span>{scope}</span><span>{format(total)} {metric === 'time' ? 'listened' : unit}</span></div>
		<p class="ranking-detail" aria-live="polite">{#if selectedRanking}{selectedRanking[0]} · {format(selectedRanking[1])} {unit}{:else}Size shows {unit} · select a fish or drag to explore.{/if}</p>
		<div class="ranking-chart">
			<DirectorChart directors={rankingNodes} {showNames} selected={selectedRanking?.[0] ?? ''}
				ariaLabel={`Top ten ${groups[group].toLowerCase()} by ${unit}. Select a fish for details, or drag the shapes.`}
				valueLabel={unit} formatValue={format} formatName={shortName} emptyMessage={`No ${groups[group].toLowerCase()} for this selection.`}
				onselect={name => selectedName = selectedName === name ? '' : name} />
		</div>
		<footer class="chart-note">{count(scopedTracks.length)} tracks · ranked by {unit}.{#if metric === 'time'} Full track length × counted plays.{#if missingDuration} {count(missingDuration)} plays have no recorded track length.{/if}{/if}</footer>
	</section>
</div>

<style>
	.musicolet-panel { display:grid; grid-template-columns:minmax(0,1.1fr) minmax(0,1fr); gap:clamp(24px,4vw,64px); margin-top:80px; }
	section { min-width:0; }
	.heading { display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:12px; padding-bottom:14px; border-bottom:1px solid currentColor; }
	h2 { margin:0; font:400 clamp(2rem,3.2vw,3.4rem)/1 var(--mfont); }
	.heading :global(.minimal-select) { font-size:.9rem; }
	button { color:inherit; background:transparent; font:inherit; margin:0; border-radius:0; cursor:pointer; }
	button:focus-visible { outline:2px solid var(--heart); outline-offset:3px; }
	.chart-controls { display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:8px 16px; margin-top:8px; min-height:44px; font-size:.9rem; }
	label { display:flex; align-items:center; gap:8px; }
	.back { padding:8px 0; color:var(--heart); text-decoration:underline; text-underline-offset:4px; }
	.chart-caption, .chart-note { font-size:.875rem; line-height:1.5; opacity:.65; }
	.chart-caption { margin-top:4px; }
	.decades { display:grid; grid-template-columns:repeat(var(--columns),minmax(var(--column-width),1fr)); overflow-x:auto; padding:24px 3px 4px; }
	.column { min-width:0; padding:0; border:0; }
	.column.muted { opacity:.35; }
	.column.selected { color:var(--heart); }
	.plot { display:flex; align-items:end; justify-content:center; height:300px; padding-top:32px; border-bottom:1px solid color-mix(in srgb,currentColor 30%,transparent); }
	.stem { position:relative; display:block; width:14px; min-height:3px; border:1px solid currentColor; border-radius:8px 8px 0 0; }
	.stem.empty { min-height:0; border:0; }
	.bar-fill { display:block; border-radius:inherit; overflow:hidden; }
	.value { position:absolute; bottom:calc(100% + 7px); left:50%; transform:translateX(-50%); font-size:.9rem; white-space:nowrap; font-variant-numeric:tabular-nums; }
	.tick { display:block; padding-top:12px; font-size:.875rem; }
	.chart-note { margin-top:16px; }
	.ranking-summary { display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:8px; min-height:44px; padding-block:12px; font-size:.9rem; }
	.ranking-summary > span:first-child { color:var(--heart); }
	.ranking-summary > span:last-child { opacity:.65; }
	.ranking-controls { display:flex; align-items:center; gap:8px; min-width:0; }
	.names-toggle { display:grid; place-items:center; width:36px; min-height:44px; padding:6px; border:0; opacity:.65; }
	.names-toggle:hover { opacity:1; }
	.names-toggle[aria-pressed="true"] { color:var(--heart); opacity:1; }
	.names-toggle svg { display:block; width:22px; height:22px; }
	.ranking-detail { min-height:2.8em; font-size:.875rem; line-height:1.4; opacity:.65; overflow-wrap:anywhere; }
	.ranking-chart { min-width:0; }
	.empty { margin:24px 0; font-size:1rem; opacity:.65; }
	@media(max-width:800px) and (orientation:portrait) { .musicolet-panel { grid-template-columns:1fr; gap:56px; } .plot { height:250px; } }
	@media(orientation:landscape) {
		.release-section, .ranking-section { display:flex; flex-direction:column; min-height:0; }
		h2 { font-size:clamp(24px,5svh,48px); }
		.heading { flex:none; padding-bottom:10px; }
		.chart-controls, .chart-caption, .ranking-summary, .ranking-detail, .chart-note { flex:none; }
		.decades { flex:1; min-height:0; }
		.column { display:flex; flex-direction:column; min-height:0; }
		.plot { flex:1; width:100%; height:auto; min-height:0; }
		.ranking-chart { display:flex; flex-direction:column; flex:1; min-height:0; }
		.ranking-chart :global(svg) { flex:1; min-height:0; height:0; width:100%; }
		.chart-note { margin-top:12px; }
	}
</style>
