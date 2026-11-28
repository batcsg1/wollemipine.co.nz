<script lang="ts" module>
	export type Article = {
		title: string;
		source: string;
		date: string;
		summary: string;
		href: string;
		/** fallback photo (the site's own), shown when the article has none or it fails to load */
		image: string;
		imageAlt: string;
		imageCredit: string;
		/** the article's own lead photo, loaded from the publisher */
		articlePhoto?: { src: string; alt: string; credit: string };
	};
</script>

<script lang="ts">
	import { onMount } from 'svelte';

	let { articles, interval = 6000 }: { articles: Article[]; interval?: number } = $props();

	let index = $state(0);
	let perView = $state(1);
	let paused = $state(false);
	let reducedMotion = $state(false);
	// hrefs of articles whose publisher photo failed to load
	let failed = $state<Record<string, boolean>>({});

	function photoFor(article: Article) {
		if (article.articlePhoto && !failed[article.href]) return article.articlePhoto;
		return { src: article.image, alt: article.imageAlt, credit: article.imageCredit };
	}

	// Last index that still fills the view, so the deck never slides past its end
	let maxIndex = $derived(Math.max(0, articles.length - perView));

	onMount(() => {
		const wide = matchMedia('(min-width: 1024px)');
		const medium = matchMedia('(min-width: 640px)');
		const motion = matchMedia('(prefers-reduced-motion: reduce)');

		const update = () => {
			perView = wide.matches ? 3 : medium.matches ? 2 : 1;
			reducedMotion = motion.matches;
			index = Math.min(index, Math.max(0, articles.length - perView));
		};

		update();
		for (const mq of [wide, medium, motion]) mq.addEventListener('change', update);
		return () => {
			for (const mq of [wide, medium, motion]) mq.removeEventListener('change', update);
		};
	});

	// Auto-advance one card at a time, looping back to the start
	$effect(() => {
		if (paused || reducedMotion || maxIndex === 0) return;
		const id = setInterval(() => {
			index = index >= maxIndex ? 0 : index + 1;
		}, interval);
		return () => clearInterval(id);
	});

	function prev() {
		index = index <= 0 ? maxIndex : index - 1;
	}

	function next() {
		index = index >= maxIndex ? 0 : index + 1;
	}
</script>

<div
	class="carousel"
	role="region"
	aria-roledescription="carousel"
	aria-label="Further reading"
	onmouseenter={() => (paused = true)}
	onmouseleave={() => (paused = false)}
	onfocusin={() => (paused = true)}
	onfocusout={() => (paused = false)}
>
	<div class="viewport">
		<ul class="track" style:--index={index} style:--per-view={perView}>
			{#each articles as article, i (article.href)}
				{@const photo = photoFor(article)}
				<li
					class="card"
					aria-roledescription="slide"
					aria-label="{i + 1} of {articles.length}"
					aria-hidden={i < index || i >= index + perView}
				>
					<figure class="media">
						<img
							src={photo.src}
							alt={photo.alt}
							loading="lazy"
							decoding="async"
							referrerpolicy="no-referrer"
							onerror={() => (failed[article.href] = true)}
						/>
						<figcaption>{photo.credit}</figcaption>
					</figure>
					<div class="body">
						<span class="meta">{article.source} · {article.date}</span>
						<h3>{article.title}</h3>
						<p>{article.summary}</p>
						<a
							class="text-link"
							href={article.href}
							target="_blank"
							rel="noopener noreferrer"
							tabindex={i < index || i >= index + perView ? -1 : 0}
						>
							Read the article
						</a>
					</div>
				</li>
			{/each}
		</ul>
	</div>

	{#if maxIndex > 0}
		<div class="controls">
			<button class="arrow" onclick={prev} aria-label="Previous article">
				<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M15 5l-7 7 7 7" /></svg>
			</button>
			<div class="dots">
				{#each { length: maxIndex + 1 } as _, i (i)}
					<button
						class="dot"
						class:active={i === index}
						aria-label="Go to article {i + 1}"
						aria-current={i === index}
						onclick={() => (index = i)}
					></button>
				{/each}
			</div>
			<button class="arrow" onclick={next} aria-label="Next article">
				<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 5l7 7-7 7" /></svg>
			</button>
		</div>
	{/if}
</div>

<style>
	.carousel {
		--gap: 20px;
	}

	.viewport {
		overflow: hidden;
	}

	.track {
		display: flex;
		gap: var(--gap);
		margin: 0;
		padding: 0;
		list-style: none;
		/* step = one card width + one gap */
		transform: translateX(calc(var(--index) * -1 * (100% + var(--gap)) / var(--per-view)));
		transition: transform 0.9s cubic-bezier(0.65, 0, 0.35, 1);
	}

	.card {
		flex: 0 0 calc((100% - (var(--per-view) - 1) * var(--gap)) / var(--per-view));
		display: flex;
		flex-direction: column;
		background: var(--grad-bg);
		border: 1px solid var(--line-strong);
		border-image: var(--fade-box) 1;
	}

	.media {
		position: relative;
		margin: 0;
		aspect-ratio: 4 / 3;
		overflow: hidden;
		background: var(--grad-surface);
	}

	.media img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: 50% 35%;
	}

	.media figcaption {
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0;
		padding: 24px 12px 8px;
		background: linear-gradient(to top, rgba(0, 0, 0, 0.7), transparent);
		color: #e6e6e6;
		font-family: var(--font-mono);
		font-size: 0.6875rem;
	}

	.body {
		display: flex;
		flex-direction: column;
		gap: 12px;
		flex: 1;
		padding: 22px 22px 26px;
	}

	.meta {
		color: var(--accent-text);
		font-family: var(--font-mono);
		font-size: 0.6875rem;
		letter-spacing: 0.08em;
		text-transform: uppercase;
	}

	h3 {
		font-size: 1.625rem;
	}

	p {
		flex: 1;
		font-size: 0.9375rem;
	}

	.text-link {
		align-self: flex-start;
	}

	.controls {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 16px;
		margin-top: 24px;
	}

	.arrow {
		display: grid;
		place-items: center;
		width: 38px;
		height: 38px;
		padding: 0;
		background: none;
		border: 1px solid var(--line-strong);
		color: var(--text);
		cursor: pointer;
	}

	.arrow:hover {
		color: var(--accent-text);
		border-color: var(--accent-text);
	}

	.arrow svg {
		width: 18px;
		height: 18px;
		fill: none;
		stroke: currentColor;
		stroke-width: 2;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.dots {
		display: flex;
		gap: 8px;
	}

	.dot {
		width: 8px;
		height: 8px;
		padding: 0;
		border: none;
		background: var(--line-strong);
		cursor: pointer;
		transition:
			background 0.3s,
			width 0.3s;
	}

	.dot.active {
		width: 24px;
		background: var(--accent-text);
	}

	@media (prefers-reduced-motion: reduce) {
		.track {
			transition: none;
		}
	}
</style>
