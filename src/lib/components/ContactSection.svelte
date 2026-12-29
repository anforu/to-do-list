<script lang="ts">
	const contactMethods = [
		{
			title: 'Developer',
			value: 'Anyelo Fonseca Rubi',
			href: null
		},
		{
			title: 'Personal email',
			value: 'anye824@gmail.com',
			href: 'mailto:anye824@gmail.com'
		},
		{
			title: 'Phone',
			value: '+506 5705 2625',
			href: 'tel:+50657052625'
		},
		{
			title: 'LinkedIn',
			value: 'linkedin.com/in/anyelo-fonseca-rubi',
			href: 'https://www.linkedin.com/in/anyelo-fonseca-rubi'
		}
	];
</script>

<section class="contact-section" aria-labelledby="contact-title">
	<div class="section-intro">
		<p class="eyebrow">GET IN TOUCH</p>
		<h2 id="contact-title">Contact us</h2>
	</div>
	<ul class="contact-grid">
		{#each contactMethods as method (method.title)}
			<li class="contact-card">
				<h3>{method.title}</h3>
				{#if method.href}
					<a
						href={method.href}
						target={method.href.startsWith('https://') ? '_blank' : undefined}
						rel={method.href.startsWith('https://') ? 'noreferrer' : undefined}
					>
						{method.value}
						{#if method.href.startsWith('https://')}<span class="sr-only">(opens in a new tab)</span>{/if}
					</a>
				{:else}
					<p>{method.value}</p>
				{/if}
			</li>
		{/each}
	</ul>
</section>

<style>
	.contact-section {
		margin-top: 28px;
		padding: clamp(22px, 4vw, 36px);
		border: 1px solid var(--color-border);
		border-radius: 20px;
		background: linear-gradient(145deg, #1d2c37, #192731);
		box-shadow: 0 18px 48px rgb(0 0 0 / 18%);
	}

	.section-intro {
		margin-bottom: 23px;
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
		margin: 0;
		color: var(--color-text);
		font-size: clamp(24px, 3vw, 32px);
		font-weight: 740;
		letter-spacing: -0.035em;
	}

	.contact-grid {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 12px;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.contact-card {
		min-width: 0;
		padding: 16px;
		border: 1px solid #40535e;
		border-radius: 12px;
		background: #24343e;
	}

	.contact-card:first-child {
		border-color: #698f8c;
		background: #20353b;
	}

	h3 {
		margin: 0 0 9px;
		color: var(--color-text);
		font-size: 14px;
		font-weight: 680;
	}

	.contact-card p,
	.contact-card a {
		display: inline-block;
		max-width: 100%;
		margin: 0;
		overflow-wrap: anywhere;
		color: var(--color-text-muted);
		font-size: 14px;
		line-height: 1.6;
	}

	.contact-card a {
		color: #a7e8dc;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
	}

	.contact-card a:hover {
		color: #d3fff4;
		text-decoration-thickness: 2px;
	}

	.sr-only {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip: rect(0, 0, 0, 0);
		white-space: nowrap;
		clip-path: inset(50%);
	}

	@media (max-width: 900px) {
		.contact-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (max-width: 560px) {
		.contact-section {
			margin-top: 18px;
			padding: 20px 16px;
			border-radius: 16px;
		}

		.section-intro {
			margin-bottom: 18px;
			text-align: left;
		}

		.contact-grid {
			grid-template-columns: minmax(0, 1fr);
			gap: 9px;
		}

		.contact-card {
			padding: 14px;
		}
	}
</style>
