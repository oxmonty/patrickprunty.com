<script lang="ts">
	import EditorialPage from '$lib/components/editorial-page.svelte';
	import Seo from '$lib/components/seo.svelte';
	import { pageMeta } from '$lib/config/pages';
	import { site } from '$lib/config/site';
	import portrait from '../../static/portrait.svg?raw';

	const meta = pageMeta('/');
</script>

<Seo path={meta.path} description={meta.description} />

<EditorialPage>
	<article>
		<div class="article-intro">
			<h2>About.</h2>
		</div>

		<section class="cols">
			<div>
				<p>
					Hey, I’m Patrick, an Irish <a href="/code">software engineer</a> and
					<a href="/blog">writer</a> from Dublin, currently based in London, where I work at
					<a
						href="https://open.spotify.com"
						target="_blank"
						rel="noopener noreferrer"
						aria-label="Spotify (opens in a new tab)"
						>Spotify<span aria-hidden="true" class="external-arrow"></span></a
					>.
				</p>
				<p>
					Outside of work, I develop <a href="/projects">open-source software</a>, compete in
					<a
						href={site.links.strava}
						target="_blank"
						rel="noopener noreferrer"
						aria-label="Endurance sports on Strava (opens in a new tab)"
						>endurance sports<span aria-hidden="true" class="external-arrow"></span></a
					>, and experiment with different forms of digital media.
				</p>
				<p>Here is where I get to share my discoveries with you.</p>
				<p>If you'd like to get in touch, don't hesitate; it would be lovely to hear from you.</p>

				<!--
					Ported from v1: drawn as a CSS mask rather than an <img>, so the mark
					takes the page's ink colour instead of the SVG's hardcoded black.
				-->
				<div class="signature-row">
					<span class="signature" role="img" aria-label="Patrick Prunty's signature"></span>
				</div>
			</div>

			<div class="mobile-first">
				<div class="portrait" role="img" aria-label="Patrick Prunty">
					{@html portrait}
				</div>
			</div>
		</section>
	</article>
</EditorialPage>

<style>
	.portrait :global(svg) {
		display: block;
		width: 100%;
		height: auto;
		max-height: calc(100dvh - 2rem);
	}

	.signature-row {
		display: flex;
		justify-content: flex-end;
		margin-top: 2rem;
	}

	.signature {
		display: block;
		width: 240px;
		aspect-ratio: 1634 / 793;
		background-color: var(--ink);
		opacity: 0.9;
		mask: url('/signature.svg') no-repeat center / contain;
	}

	@media screen and (max-width: 800px) {
		article p {
			font-size: 0.9474rem;
			line-height: 1.5;
		}

		.signature {
			width: 210px;
		}
	}
</style>
