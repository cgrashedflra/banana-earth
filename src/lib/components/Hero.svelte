<script lang="ts">
	const badgeText = "Building the World's First Circular Banana Economy";
</script>

<section class="mx-auto w-full max-w-7xl px-6 pb-16 pt-4 lg:px-8">
	<div class="grid items-center gap-12 lg:grid-cols-2 lg:gap-8">
		<div class="flex flex-col gap-10 lg:py-12">
			<div class="flex flex-col gap-6">
				<div
					class="inline-flex w-fit items-center gap-2.5 rounded-[23px] border border-badge-border bg-badge-bg px-5 py-2.5"
				>
					<img src="/icons/leaf.png" alt="" aria-hidden="true" class="size-5 shrink-0" />
					<p class="text-base font-semibold text-green-dark">{badgeText}</p>
				</div>

				<h1 class="font-heading text-[clamp(2.75rem,6vw,4.5rem)] font-bold leading-[1.05] text-green-dark">
					Every Banana.
					<span class="block text-orange-primary">Zero Waste.</span>
					Stronger Farmers.
				</h1>

				<p class="max-w-[518px] text-lg leading-[1.6] tracking-[0.07em] text-black">
					We help farmers earn more, eliminate banana waste, and create sustainable products that
					benefit people, businesses, and the planet.
				</p>
			</div>

			<div class="flex flex-wrap items-end gap-10">
				<a
					href="#"
					class="inline-flex items-center gap-6 rounded-full bg-gradient-to-t from-orange-primary from-[3.731%] to-orange-secondary to-[98.507%] px-[34px] py-5 text-base font-semibold text-white"
				>
					Become a Partner
					<img src="/icons/arrow.svg" alt="" aria-hidden="true" class="size-4" />
				</a>

				<a
					href="#"
					class="inline-flex h-[62px] items-center gap-6 rounded-full border border-green-dark px-[34px] py-5 text-base font-semibold text-green-dark"
				>
					<img src="/icons/play-button.png" alt="" aria-hidden="true" class="size-9 shrink-0" />
					Watch Our Story
				</a>
			</div>
		</div>

		<div class="relative overflow-hidden lg:min-h-[642px]">
			<img
				src="/banana_splash.png"
				alt="Fresh bananas on green leaves with an orange splash"
				class="h-full w-full object-contain object-center"
			/>
		</div>
	</div>
</section>

<style>
	h1 {
		font-family: var(--font-heading);
	}
</style>
