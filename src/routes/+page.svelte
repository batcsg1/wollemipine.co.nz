<script lang="ts">
	import myWollemi from '#lib/assets/mywollemi.webp';
	import chch1 from '#lib/assets/christchurch_wollemi1.webp';
	import chch2 from '#lib/assets/christchurch_wollemi2.webp';
	import chch3 from '#lib/assets/christchurch_wollemi3.webp';
	import chch4 from '#lib/assets/christchurch_wollemi4.webp';
	import dud1 from '#lib/assets/dunedin_wollemi1.webp';
	import dud2 from '#lib/assets/dunedin_wollemi2.webp';
	import ArticleCarousel, { type Article } from '#lib/components/ArticleCarousel.svelte';

	const stats = [
		{ value: '~200 million years', label: 'Age of the oldest fossils linked to its lineage.' },
		{ value: '1994', label: 'Found alive in Wollemi National Park, New South Wales.' },
		{
			value: '2013',
			label: "New Zealand's first, planted at Christchurch Botanic Gardens (NZ Tree Register)."
		}
	];

	const facts = [
		{ term: 'Species', value: '<em>Wollemia nobilis</em>' },
		{ term: 'Family', value: 'Araucariaceae' },
		{ term: 'NZ relative', value: 'Kauri (<em>Agathis australis</em>)' },
		{ term: 'Native to', value: 'Wollemi National Park, NSW' },
		{ term: 'Wild status', value: 'Critically Endangered' },
		{ term: 'Known for', value: 'Knobbly, bubbled dark bark' }
	];

	const guides = [
		{
			title: 'By region',
			body: "[TO WRITE: frost, wind and rainfall notes for Northland through Southland, from NZ growers' experience.]",
			link: 'Regional guide'
		},
		{
			title: 'Pot or ground',
			body: '[TO WRITE: container size, potting mix, drainage, when to plant out, and how big it gets.]',
			link: 'Planting guide'
		},
		{
			title: 'When it sulks',
			body: '[TO WRITE: browning tips, root problems, pests and other common questions, with photos.]',
			link: 'Troubleshooting'
		}
	];

	const specimens = [
		{
			place: 'Christchurch Botanic Gardens',
			town: 'Christchurch, Canterbury',
			planted: 'Planted 2013 · first in NZ',
			photos: [
				{ src: chch1, alt: 'A tall, narrow Wollemi pine on a lawn at dusk, with glasshouses behind it' },
				{ src: chch2, alt: 'A young Wollemi pine in a bark-mulched bed beside a large spreading tree' },
				{ src: chch3, alt: 'A slender Wollemi pine with yellow-green fronds on a lawn beside a path' },
				{ src: chch4, alt: 'A Wollemi pine with a bare lower trunk beside a garden path' }
			]
		},
		{
			place: 'Dunedin Botanic Garden',
			town: 'Dunedin, Otago',
			planted: '[YEAR PLANTED]',
			photos: [
				{ src: dud1, alt: 'A staked young Wollemi pine with round cones at its branch tips, among grey-green shrubs' },
				{ src: dud2, alt: 'A small Wollemi pine with yellow-green fronds in a mulched bed between shrubs' }
			]
		}
	];

	const nurseries: { name: string; detail: string; href?: string }[] = [
		{
			name: 'The Plant Company',
			detail: "Napier, Hawke's Bay · online, ships NZ-wide",
			href: 'https://www.theplantcompany.co.nz/shop/plants/latin/w/wollemia'
		},
		{
			name: 'Ambrosia Nurseries',
			detail: 'Prebbleton, Canterbury · licensed NZ grower, sold through garden centres',
			href: 'https://www.gardeningsolutionz.co.nz/'
		}
	];

	// Cards show the article's own photo (loaded from the publisher) when it has one,
	// otherwise one of the site's own photos
	const ownPhoto = (where: string) => `Photo: Samuel Batchelor · ${where}`;

	const furtherReading: Article[] = [
		{
			title: 'Help Us Buy a Dinosaur',
			source: 'NZ Plant Conservation Network',
			date: '14 Oct 2005',
			summary:
				"When the first Wollemi pines went to auction at Sotheby's, the NZPCN appealed for funds to buy a grove of five, named the Given Collection after botanist David Given, with one to be planted at each of New Zealand's main botanic gardens.",
			href: 'https://www.nzpcn.org.nz/nzpcn/news/news-flash-help-us-buy-a-dinosaur/',
			image: dud1,
			imageAlt: 'A staked young Wollemi pine with cones at its branch tips',
			imageCredit: ownPhoto('Dunedin Botanic Garden')
		},
		{
			title: 'Rare old tree planted in Garden City',
			source: 'RNZ',
			date: '30 Jan 2013',
			summary:
				"New Zealand's first Wollemi pine went into the ground at Christchurch Botanic Gardens to mark the gardens' 150th anniversary, on the same day the Gondwana Garden opened.",
			href: 'https://www.rnz.co.nz/news/national/126851/rare-old-tree-planted-in-garden-city',
			image: chch1,
			imageAlt: 'A tall, narrow Wollemi pine on a lawn at dusk',
			imageCredit: ownPhoto('Christchurch Botanic Gardens')
		},
		{
			title: 'Rare Wollemi tree at Auckland Botanic Gardens',
			source: 'OurAuckland, Auckland Council',
			date: 'Dec 2015',
			summary:
				"Auckland Botanic Gardens announced a conservation refuge for six endangered Wollemi pines in its Gondwana Arboretum, where the kauri's Australian cousin joins other ancient southern plants.",
			href: 'https://ourauckland.aucklandcouncil.govt.nz/news/2015/12/wollemi',
			image: dud2,
			imageAlt: 'A small Wollemi pine with yellow-green fronds in a mulched bed',
			imageCredit: ownPhoto('Dunedin Botanic Garden')
		},
		{
			title: 'Scion hosts ceremonial planting of Gallipoli and Wollemi pine',
			source: 'Rotorua Daily Post, NZ Herald',
			date: '18 May 2017',
			summary:
				"Scion planted a Wollemi pine at its Rotorua campus for International Fascination of Plants Day in its 70th year. The article notes that all of New Zealand's Wollemi pines originate from Scion's tissue-culture collection.",
			href: 'https://www.nzherald.co.nz/rotorua-daily-post/news/scion-hosts-ceremonial-planting-of-gallipoli-and-wollemi-pine/LW3I64YJQHQETEQZPMHWKKEE3Q',
			image: myWollemi,
			imageAlt: 'A young Wollemi pine with bright green fronds in a blue pot',
			imageCredit: ownPhoto('my own tree'),
			articlePhoto: {
				src: 'https://www.nzherald.co.nz/resizer/v2/LYS7YRXROLR2XAZYCWD76DPD6Q.jpg?auth=a3f457c91ddf535a5ef6874564fa85dca7caca5b659160eaa5a3efc6bad7f231&width=1200&height=675&quality=70&smart=true',
				alt: 'Cathy Hargreaves and Alison Stewart examine the Wollemi pine after planting it at the Scion campus',
				credit: 'Photo: Supplied, via Rotorua Daily Post'
			}
		},
		{
			title: "Planting significant trees for Fascination of Plants Day and Scion's 70th year",
			source: 'Scion',
			date: '2017',
			summary:
				"Scion's own account of the significant trees planted at its Rotorua campus in 2017, a Wollemi pine among them, to mark Fascination of Plants Day and the institute's 70th year.",
			href: 'https://scionresearch.com/news-and-events/news/2017/planting-significant-trees-for-fascination-of-plants-day-and-scions-70th-year',
			image: chch3,
			imageAlt: 'A slender Wollemi pine with yellow-green fronds on a lawn',
			imageCredit: ownPhoto('Christchurch Botanic Gardens')
		},
		{
			title: 'Rare conifers on show in Botanic Gardens',
			source: 'Newsline, Christchurch City Council',
			date: '10 Jul 2020',
			summary:
				"Six Wollemi pines were planted in an avenue near the Visitor Centre at Christchurch Botanic Gardens, joining the country's first, planted near the children's playground in 2013. Another group was planned for the Gondwana garden.",
			href: 'https://newsline.ccc.govt.nz/news/story/rare-conifers-on-show-in-botanic-gardens',
			image: chch4,
			imageAlt: 'A Wollemi pine beside a garden path',
			imageCredit: ownPhoto('Christchurch Botanic Gardens'),
			articlePhoto: {
				src: 'https://newsline.ccc.govt.nz/assets/Newsline/2020/07-July-2020/SQ-Trees-2-v2__FillWzg1NSw0ODFd.jpg',
				alt: 'Newly planted Wollemi pines at Christchurch Botanic Gardens',
				credit: 'Photo: Christchurch City Council'
			}
		}
	];
</script>

<svelte:head>
	<title>WollemiPine.co.nz</title>
	<meta
		name="description"
		content="A New Zealand guide to the Wollemi pine: what it is, how it grows here, and where you can see one."
	/>
</svelte:head>

<!-- Hero -->
<section class="hero">
	<div class="container split">
		<div>
			<span class="eyebrow">Wollemia nobilis · Aotearoa New Zealand</span>
			<h1>Kauri's lost cousin, growing in New&nbsp;Zealand.</h1>
			<p class="lede">
				The Wollemi pine was known only from fossils until living trees were found in an Australian
				canyon in 1994. This is a New Zealand guide to what it is, how it grows here, and where you
				can stand next to one.
			</p>
			<div class="actions">
				<a class="btn" href="#see-one">Find a Wollemi near you</a>
				<a class="text-link" href="#the-tree">Read the story</a>
			</div>
		</div>

		<figure class="photo">
			<img
				src={myWollemi}
				alt="A young Wollemi pine with bright green fronds, growing in a blue pot in a New Zealand garden"
				width="1080"
				height="1440"
				fetchpriority="high"
			/>
			<figcaption>My own Wollemi pine · Photo: Samuel Batchelor</figcaption>
		</figure>
	</div>
</section>

<!-- Stats -->
<section class="stats section--alt">
	<div class="container stat-grid">
		{#each stats as stat (stat.value)}
			<div class="stat">
				<h3>{stat.value}</h3>
				<p>{stat.label}</p>
			</div>
		{/each}
	</div>
</section>

<!-- The tree -->
<section id="the-tree" class="section">
	<div class="container split">
		<div>
			<span class="eyebrow">The tree</span>
			<h2 class="section-title">A conifer everyone thought was extinct.</h2>
			<div class="prose">
				<p>
					In 1994 a New South Wales parks ranger, David Noble, abseiled into a remote sandstone
					canyon and found a stand of trees no botanist could name. They turned out to be a third
					living branch of the Araucariaceae, the family that also holds New Zealand's kauri and the
					Norfolk Island pine.
				</p>
				<p>
					Fewer than a hundred mature trees are known in the wild and the site is kept secret.
					Growing it in gardens around the world is part of the plan to keep the species alive.
				</p>
			</div>
			<div class="actions">
				<a class="text-link" href="/">Full story and botany</a>
			</div>
		</div>

		<dl class="table">
			{#each facts as fact (fact.term)}
				<div class="row">
					<dt>{fact.term}</dt>
					<dd>{@html fact.value}</dd>
				</div>
			{/each}
		</dl>
	</div>
</section>

<!-- Growing in NZ -->
<section id="growing" class="section section--alt">
	<div class="container">
		<span class="eyebrow">Growing in NZ</span>
		<h2 class="section-title">Written for our<br />climate, not Sydney's.</h2>
		<p class="lede">
			Most care advice online assumes Australian or British conditions. These guides are organised
			around New Zealand regions and seasons.
		</p>

		<div class="cards">
			{#each guides as guide (guide.title)}
				<article class="card">
					<h3>{guide.title}</h3>
					<p>{guide.body}</p>
					<a class="text-link" href="/">{guide.link}</a>
				</article>
			{/each}
		</div>
	</div>
</section>

<!-- See one -->
<section id="see-one" class="section">
	<div class="container">
		<span class="eyebrow">See one</span>
		<h2 class="section-title">The New Zealand<br />specimen register.</h2>
		<p class="lede">
			A running list of Wollemi pines in public gardens and parks around the country. Know of one
			that's missing? Send it in.
		</p>

		<div class="register">
			{#each specimens as s, i (i)}
				<div class="register-row">
					<strong>{s.place}</strong>
					<span>{s.town}</span>
					<span class="mono">{s.planted}</span>
				</div>
			{/each}
		</div>

		{#each specimens as s (s.place)}
			<figure class="gallery">
				<div class="gallery-grid">
					{#each s.photos as photo, i (i)}
						<a class="gallery-item" href={photo.src} target="_blank" rel="noopener">
							<img src={photo.src} alt={photo.alt} loading="lazy" decoding="async" />
						</a>
					{/each}
				</div>
				<figcaption>Wollemi pines at {s.place} · Photos: Samuel Batchelor</figcaption>
			</figure>
		{/each}

		<div class="reading">
			<span class="eyebrow">Further reading</span>
			<h3 class="reading-title">The Wollemi in the New Zealand news</h3>
			<ArticleCarousel articles={furtherReading} />
		</div>

		<div class="actions">
			<a class="btn" href="/">Find a Wollemi near you</a>
			<a class="text-link" href="/">Submit a specimen</a>
		</div>
	</div>
</section>

<!-- Find a nursery -->
<section id="nursery" class="section section--alt">
	<div class="container split">
		<div>
			<span class="eyebrow">Find a nursery</span>
			<h2 class="section-title">We don't sell trees. We point you to people who do.</h2>
			<p>
				This site has no shop and takes no commission. The list links to New Zealand nurseries that
				stock legitimately propagated Wollemi pines.
			</p>
		</div>

		<ul class="table nurseries">
			{#each nurseries as n (n.name)}
				<li class="row">
					{#if n.href}
						<a href={n.href} target="_blank" rel="noopener noreferrer">{n.name}</a>
					{:else}
						<strong>{n.name}</strong>
					{/if}
					<span>{n.detail}</span>
				</li>
			{/each}
		</ul>
	</div>
</section>

<!-- About -->
<section id="about" class="section">
	<div class="container">
		<span class="eyebrow">About this site</span>
		<h2 class="section-title about-title">Independent, non-commercial, and made in New Zealand.</h2>
		<p class="lede">
			Wollemi Pine NZ is a personal project by Samuel Batchelor. It is not affiliated with, endorsed by,
			or licensed by Wollemi Australia Pty Ltd, the Botanic Gardens of Sydney, or any nursery. For
			the official conservation and licensing programme, visit
			<a href="https://wollemipine.com" target="_blank" rel="noopener">wollemipine.com</a>.
		</p>
	</div>
</section>

<style>
	/* Shared two-column layout */
	.split {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 48px clamp(32px, 5vw, 64px);
		align-items: start;
	}

	/* Hero */
	.hero {
		padding: clamp(48px, 8vw, 96px) 0 clamp(64px, 9vw, 96px);
		background: var(--grad-bg);
	}

	.hero h1 {
		font-size: clamp(2.75rem, 6.5vw, 4.5rem);
		margin-bottom: 24px;
	}

	.hero .lede {
		font-size: 1.0625rem;
		max-width: 540px;
	}

	.photo {
		position: relative;
		margin: 0;
		min-height: 400px;
		height: 100%;
		overflow: hidden;
		background: var(--grad-surface);
		border: 1px solid var(--line-strong);
		border-image: var(--fade-box) 1;
	}

	.photo img {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: cover;
		/* keep the fronds in frame when the box crops the photo */
		object-position: 50% 35%;
	}

	.photo figcaption {
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0;
		padding: 40px 20px 16px;
		background: linear-gradient(to top, rgba(0, 0, 0, 0.75), transparent);
		color: #e6e6e6;
		font-family: var(--font-mono);
		font-size: 0.75rem;
	}

	/* Stats strip */
	.stats {
		padding: 36px 0 40px;
		border-top: 1px solid var(--line);
		border-image: var(--fade-line) 1;
	}

	.stat-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 32px;
	}

	.stat {
		border-top: 3px solid var(--accent);
		border-image: var(--fade-accent) 1;
		padding-top: 16px;
	}

	.stat h3 {
		font-size: 1.75rem;
		margin-bottom: 10px;
	}

	.stat p {
		color: var(--text-muted);
		font-size: 0.8125rem;
		max-width: 340px;
	}

	/* The tree */
	.prose {
		display: grid;
		gap: 18px;
	}

	.table {
		margin: 0;
		padding: 0;
		list-style: none;
		border-top: 1px solid var(--line);
		border-image: var(--fade-line) 1;
	}

	.table .row {
		display: flex;
		justify-content: space-between;
		align-items: baseline;
		gap: 16px;
		padding: 18px 0;
		border-bottom: 1px solid var(--line);
		border-image: var(--fade-line) 1;
	}

	dt {
		color: var(--text-muted);
		font-family: var(--font-mono);
		font-size: 0.75rem;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	dd {
		margin: 0;
		color: var(--text);
		text-align: right;
	}

	/* Growing in NZ */
	.cards {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 24px;
		margin-top: 48px;
	}

	.card {
		display: flex;
		flex-direction: column;
		gap: 16px;
		padding: 28px;
		background: var(--grad-bg);
		border: 1px solid var(--line-strong);
		border-image: var(--fade-box) 1;
	}

	.card h3 {
		font-size: 1.375rem;
	}

	.card p {
		font-size: 0.9375rem;
		flex: 1;
	}

	/* Specimen register */
	.register {
		margin-top: 56px;
		border-top: 1px solid var(--line);
		border-image: var(--fade-line) 1;
	}

	.register-row {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 8px 32px;
		padding: 22px 0;
		border-bottom: 1px solid var(--line);
		border-image: var(--fade-line) 1;
		font-size: 0.9375rem;
	}

	.register-row strong {
		color: var(--text);
	}

	/* Christchurch photo gallery */
	.gallery {
		margin: 48px 0 0;
	}

	.gallery-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 16px;
	}

	.gallery-item {
		display: block;
		aspect-ratio: 3 / 5;
		overflow: hidden;
		background: var(--grad-surface);
		border: 1px solid var(--line-strong);
		border-image: var(--fade-box) 1;
	}

	.gallery-item img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: 50% 40%;
		transition: transform 0.4s ease;
	}

	.gallery-item:hover img {
		transform: scale(1.04);
	}

	.gallery figcaption {
		margin-top: 14px;
		color: var(--text-muted);
		font-family: var(--font-mono);
		font-size: 0.75rem;
	}

	.mono {
		font-family: var(--font-mono);
		font-size: 0.8125rem;
		color: var(--text-muted);
	}

	/* Nursery list: linked name on the left, detail on the right */
	.nurseries a {
		color: var(--text);
		font-weight: 600;
		text-decoration: underline;
		text-decoration-color: var(--line-strong);
		text-underline-offset: 4px;
	}

	.nurseries a:hover {
		color: var(--accent-text);
		text-decoration-color: currentColor;
	}

	.nurseries strong {
		color: var(--text);
	}

	.nurseries span {
		color: var(--text-muted);
		font-size: 0.875rem;
		text-align: right;
	}

	.reading {
		margin-top: 72px;
	}

	.reading-title {
		font-size: clamp(1.75rem, 3vw, 2.25rem);
		margin-bottom: 28px;
	}

	/* About */
	.about-title {
		max-width: 720px;
	}

	@media (max-width: 860px) {
		.split,
		.stat-grid,
		.cards {
			grid-template-columns: 1fr;
		}

		.photo {
			min-height: 0;
			aspect-ratio: 4 / 5;
		}

		.register-row {
			grid-template-columns: 1fr;
		}

		.gallery-grid {
			grid-template-columns: repeat(2, 1fr);
			gap: 12px;
		}
	}
</style>
