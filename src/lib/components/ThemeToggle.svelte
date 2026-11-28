<script lang="ts">
	import { onMount } from 'svelte';

	type Theme = 'light' | 'dark';

	let theme = $state<Theme>('dark');

	// app.html has already set data-theme before paint; pick it up here
	onMount(() => {
		theme = document.documentElement.dataset.theme === 'light' ? 'light' : 'dark';
	});

	function toggle() {
		theme = theme === 'light' ? 'dark' : 'light';
		document.documentElement.dataset.theme = theme;
		try {
			localStorage.setItem('theme', theme);
		} catch {
			// storage blocked (private mode etc.): the choice just won't persist
		}
	}

	let label = $derived(theme === 'light' ? 'Switch to dark mode' : 'Switch to light mode');
</script>

<button class="theme-toggle" onclick={toggle} aria-label={label} title={label}>
	{#if theme === 'light'}
		<!-- moon -->
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<path d="M21 12.8A9 9 0 1 1 11.2 3a7 7 0 0 0 9.8 9.8z" />
		</svg>
	{:else}
		<!-- sun -->
		<svg viewBox="0 0 24 24" aria-hidden="true">
			<circle cx="12" cy="12" r="4.5" />
			<path
				d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"
			/>
		</svg>
	{/if}
</button>

<style>
	.theme-toggle {
		display: grid;
		place-items: center;
		width: 38px;
		height: 38px;
		padding: 0;
		background: none;
		border: 1px solid var(--line-strong);
		color: var(--text);
		cursor: pointer;
		transition:
			color 0.15s,
			border-color 0.15s;
	}

	.theme-toggle:hover {
		color: var(--accent-text);
		border-color: var(--accent-text);
	}

	svg {
		width: 18px;
		height: 18px;
		fill: none;
		stroke: currentColor;
		stroke-width: 1.8;
		stroke-linecap: round;
		stroke-linejoin: round;
	}
</style>
