<footer class="site-footer">
	<nav aria-label="Footer navigation">
		<a href="#about-title">About the page</a>
		<a href="#contact-title">Contact us</a>
	</nav>
	<p>© {new Date().getFullYear()} Anyelo Fonseca Rubi. All rights reserved.</p>
</footer>

<style>
	.site-footer {
		display: grid;
		justify-items: center;
		gap: 12px;
		margin-top: 28px;
		padding: 24px 20px;
		border: 1px solid #293943;
		border-radius: 16px;
		background: linear-gradient(135deg, #16232e, #111b25);
		text-align: center;
	}

	nav {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 10px 24px;
	}

	a {
		min-height: 44px;
		display: inline-flex;
		align-items: center;
		color: #c4f0e5;
		font-size: 14px;
		font-weight: 650;
		text-decoration: underline;
		text-underline-offset: 4px;
	}

	a:hover {
		color: #fff;
	}

	.site-footer p {
		margin: 0;
		color: var(--color-text-muted);
		font-size: 14px;
		line-height: 1.5;
	}

	@media (max-width: 520px) {
		.site-footer {
			margin-top: 18px;
			padding: 20px 14px;
		}

		nav {
			gap: 6px 18px;
		}
	}
</style>
