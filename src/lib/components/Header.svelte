<script lang="ts">
	interface NavLink {
		label: string;
		href: string;
		active?: boolean;
	}

	const navLinks: NavLink[] = [
		{ label: 'Home', href: '#', active: true },
		{ label: 'About', href: '#' },
		{ label: 'For Farmers', href: '#' },
		{ label: 'Our Products', href: '#' },
		{ label: 'Impact', href: '#' },
		{ label: 'Learn', href: '#' },
		{ label: 'Contact', href: '#' }
	];

	let mobileMenuOpen = $state(false);
</script>

<header class="mx-auto flex w-full max-w-7xl items-center justify-between px-6 py-9 lg:px-8">
	<a href="/" class="relative flex h-[62px] w-[104px] shrink-0 items-center" aria-label="Banana Earth home">
		<img src="/icons/logo-circle.png" alt="Banana Earth logo" class="absolute left-0 top-0 size-[62px]" />
		<div class="absolute left-[31px] top-3 text-base font-bold leading-tight">
			<span class="block text-orange-primary">BANANA</span>
			<span class="block text-green-dark">EARTH</span>
		</div>
	</a>

	<nav class="hidden items-center gap-8 lg:flex" aria-label="Main navigation">
		{#each navLinks as link}
			{#if link.active}
				<div class="flex flex-col items-center gap-1.5">
					<a href={link.href} class="text-base font-bold text-orange-primary">{link.label}</a>
					<img src="/icons/nav-underline.png" alt="" aria-hidden="true" class="h-px w-9" />
				</div>
			{:else}
				<a href={link.href} class="text-base font-medium text-green-dark">{link.label}</a>
			{/if}
		{/each}
	</nav>

	<!-- Mobile menu button -->
	<button
		class="lg:hidden flex flex-col gap-1.5 p-2"
		aria-label="Toggle menu"
		aria-expanded={mobileMenuOpen}
		onclick={() => mobileMenuOpen = !mobileMenuOpen}
	>
		<span class="block h-0.5 w-6 bg-green-dark transition-all" class:rotate-45={mobileMenuOpen} class:translate-y-1.5={mobileMenuOpen}></span>
		<span class="block h-0.5 w-6 bg-green-dark transition-all" class:opacity-0={mobileMenuOpen}></span>
		<span class="block h-0.5 w-6 bg-green-dark transition-all" class:-rotate-45={mobileMenuOpen} class:-translate-y-1.5={mobileMenuOpen}></span>
	</button>

	<!-- Desktop CTA -->
	<a
		href="#"
		class="hidden lg:inline-flex shrink-0 items-center gap-6 rounded-full bg-gradient-to-t from-orange-primary from-[3.731%] to-orange-secondary to-[98.507%] px-[34px] py-5 text-base font-semibold text-white"
	>
		Become a Partner
		<img src="/icons/arrow.svg" alt="" aria-hidden="true" class="size-4" />
	</a>
</header>

<!-- Mobile menu -->
{#if mobileMenuOpen}
	<div class="lg:hidden fixed inset-0 z-50 bg-cream">
		<div class="mx-auto flex w-full max-w-7xl flex-col items-center gap-8 px-6 py-9">
			<div class="flex w-full items-center justify-between">
				<a href="/" class="relative flex h-[62px] w-[104px] shrink-0 items-center" aria-label="Banana Earth home">
					<img src="/icons/logo-circle.png" alt="Banana Earth logo" class="absolute left-0 top-0 size-[62px]" />
					<div class="absolute left-[31px] top-3 text-base font-bold leading-tight">
						<span class="block text-orange-primary">BANANA</span>
						<span class="block text-green-dark">EARTH</span>
					</div>
				</a>
				<button
					class="flex flex-col gap-1.5 p-2"
					aria-label="Close menu"
					aria-expanded="true"
					onclick={() => mobileMenuOpen = false}
				>
					<span class="block h-0.5 w-6 bg-green-dark rotate-45 translate-y-1.5"></span>
					<span class="block h-0.5 w-6 bg-green-dark opacity-0"></span>
					<span class="block h-0.5 w-6 bg-green-dark -rotate-45 -translate-y-1.5"></span>
				</button>
			</div>
			<nav class="flex w-full flex-col items-center gap-6" aria-label="Mobile navigation">
				{#each navLinks as link}
					<a
						href={link.href}
						class="text-2xl font-medium {link.active ? 'text-orange-primary' : 'text-green-dark'}"
						onclick={() => mobileMenuOpen = false}
					>
						{link.label}
					</a>
				{/each}
			</nav>
			<a
				href="#"
				class="inline-flex w-full items-center justify-center gap-6 rounded-full bg-gradient-to-t from-orange-primary from-[3.731%] to-orange-secondary to-[98.507%] px-[34px] py-5 text-base font-semibold text-white"
				onclick={() => mobileMenuOpen = false}
			>
				Become a Partner
				<img src="/icons/arrow.svg" alt="" aria-hidden="true" class="size-4" />
			</a>
		</div>
	</div>
{/if}
