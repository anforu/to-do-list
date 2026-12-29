<script lang="ts">
	const projectDetails = [
		{
			title: 'Frontend',
			tools: ['Svelte 5', 'TypeScript', 'Tailwind CSS', 'DaisyUI'],
			description: 'A responsive task planner with reusable components and accessible controls.'
		},
		{
			title: 'Planning',
			tools: ['Priority board', 'Drag and drop', 'Task checklists'],
			description: 'Sort tasks into focused categories and track progress as you work.'
		},
		{
			title: 'Responsive design',
			tools: ['Mobile', 'Tablet', 'Desktop'],
			description: 'Layouts adapt to different screen sizes, with touch-friendly alternatives.'
		},
		{
			title: 'Built with',
			tools: ['SvelteKit', 'Component styles', 'CSS'],
			description: 'A lightweight project organized around small, reusable Svelte components.'
		}
	];
</script>

<section class="about-section" aria-labelledby="about-title">
	<div class="section-intro">
		<p class="eyebrow">ABOUT THIS PROJECT</p>
		<h2 id="about-title">About the page</h2>
		<p class="intro-copy">
			This to-do planner is a responsive project for organizing everyday work. Add tasks, mark
			them complete, and sort them into a priority board that works across devices.
		</p>
	</div>

	<div class="details-grid">
		{#each projectDetails as detail (detail.title)}
			<article class="detail-card">
				<h3>{detail.title}</h3>
				<ul class="technology-list" aria-label={`${detail.title} features`}>
					{#each detail.tools as tool (tool)}
						<li>{tool}</li>
					{/each}
				</ul>
				<p>{detail.description}</p>
			</article>
		{/each}
	</div>
</section>

<style>
	.about-section {
		margin-top: 40px;
		padding: clamp(22px, 4vw, 38px);
		border: 1px solid var(--color-border);
		border-radius: 20px;
		background:
			radial-gradient(ellipse at 50% 0, rgb(91 150 151 / 9%), transparent 58%),
			linear-gradient(145deg, #1d2c37, #192731);
		box-shadow: 0 18px 48px rgb(0 0 0 / 18%);
	}

	.section-intro {
		max-width: 720px;
		margin: 0 auto 26px;
		text-align: center;
	}

	.eyebrow {
		margin: 0 0 7px;
		color: var(--color-accent);
		font-size: 12px;
		font-weight: 750;
		letter-spacing: 0.13em;
	}

	h2 {
		margin: 0 0 15px;
		color: var(--color-text);
		font-size: clamp(24px, 3vw, 32px);
		font-weight: 740;
		letter-spacing: -0.035em;
	}

	.intro-copy {
		margin: 0;
		color: var(--color-text-muted);
		font-size: 15px;
		line-height: 1.75;
	}

	.details-grid {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 14px;
	}

	.detail-card {
		min-width: 0;
		padding: 18px;
		border: 1px solid #40535e;
		border-radius: 13px;
		background: linear-gradient(145deg, #263741, #22323c);
	}

	h3 {
		margin: 0 0 11px;
		color: var(--color-text);
		font-size: 15px;
		font-weight: 680;
	}

	.technology-list {
		display: flex;
		flex-wrap: wrap;
		gap: 7px;
		margin: 0 0 11px;
		padding: 0;
		list-style: none;
	}

	.technology-list li {
		padding: 5px 9px;
		border: 1px solid #45656a;
		border-radius: 999px;
		background: #1c363c;
		color: #c4f0e5;
		font-size: 14px;
		font-weight: 650;
		line-height: 1.35;
	}

	.detail-card p {
		margin: 0;
		color: var(--color-text-muted);
		font-size: 14px;
		line-height: 1.65;
	}

	@media (max-width: 560px) {
		.about-section {
			margin-top: 28px;
			padding: 20px 16px;
			border-radius: 16px;
		}

		.section-intro {
			margin-bottom: 20px;
			text-align: left;
		}

		.intro-copy {
			font-size: 14px;
		}

		.details-grid {
			grid-template-columns: minmax(0, 1fr);
			gap: 10px;
		}

		.detail-card {
			padding: 15px;
		}
	}
</style>
