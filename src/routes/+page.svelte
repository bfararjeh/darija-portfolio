<script>
	//@ts-nocheck
	import { asset } from '$app/paths';
	import Instagram from '#lib/icons/Instagram.svelte';
	import Mail from '#lib/icons/Mail.svelte'

	const hero = { src: 'photos/darija.jpg', alt: 'Describe the photo for screen readers' };
	const instagram = { label: '@dariute', url: 'https://instagram.com/dariute' };

	const photos = [
		{ src: 'photos/gallery/img1.jpg', title: 'EIVILĖ', ratio: '3 / 4' },
		{
			src: 'photos/gallery/img2.jpg',
			title: 'MONIKA DIRSYTĖ X VINCAS ALESIUS - „Rehearsal”',
			ratio: '6/8'
		},
		{
			src: 'photos/gallery/img6.jpg',
			title: 'MONIKA DIRSYTĖ X VINCAS ALESIUS - „Rehearsal”',
			ratio: '1/1'
		},
		{
			src: 'photos/gallery/img7.jpg',
			title: 'MONIKA DIRSYTĖ X VINCAS ALESIUS - „Rehearsal”',
			ratio: '2 / 4'
		},
		{ src: 'photos/gallery/img3.jpg', title: 'Praktiškai', ratio: '3/2' },
		{ src: 'photos/gallery/img4.jpg', title: 'AUGUSTĖ', ratio: '3 / 4' },
		{
			src: 'photos/gallery/img5.jpg',
			title: 'Louis Tomlinson - „Faith in the Future”',
			ratio: '3 / 4'
		}
	];

	let dialog = $state();
	let active = $state(null);

	function openFrame(photo) {
		active = photo;
		dialog.showModal();
	}
</script>

<svelte:head>
	<title>Darija Gaivenyté - Photography</title>
	<meta name="description" content="Photography portfolio of Darija Gaivenyté." />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,100..900&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div
	class="relative min-h-screen bg-[#d4d6d5] text-[#17191a]"
	style="font-family: 'Archivo', system-ui, sans-serif;"
>
	<div class="px-5 pb-5 sm:px-10 sm:pb-10 lg:px-16">
		<!-- Header + Hero -->
		<section class="flex min-h-svh flex-col pb-6">
			<header class="flex items-baseline justify-end gap-6 py-6 text-sm">
				<nav class="flex gap-5">
					<a
						class="underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#17191a]"
						href="#photography"
					>
						Photography
					</a>
					<a
						class="underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#17191a]"
						href="#film"
					>
						Film
					</a>
					<a
						class="underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#17191a]"
						href="#contact"
					>
						Contact
					</a>
				</nav>
			</header>

			<div class="grid flex-1 gap-8 lg:grid-cols-2 lg:gap-16">
				<div class="flex flex-col justify-center">
					<h1
						class="text-[clamp(3.5rem,7vw,8.5rem)] leading-[0.9] tracking-tight wrap-break-word"
						style="font-weight: 800; font-stretch: 125%;"
					>
						Darija
					</h1>
					<p class="mt-8 max-w-md text-lg leading-snug text-[#3d4143]">Student Photographer</p>
				</div>

				<div class="relative min-h-[50svh] overflow-hidden">
					{#if hero.src}
						<img
							src={asset(`${hero.src}`)}
							alt={hero.alt}
							fetchpriority="high"
							class="absolute inset-0 h-full w-full rounded-md object-cover"
						/>
					{/if}
				</div>
			</div>
		</section>

		<!-- Photography -->
		<section id="photography" class="scroll-mt-6 pt-16 pb-24">
			<h2 class="mb-6 text-2xl font-semibold">Photography</h2>

			<div class="columns-1 gap-4 sm:columns-2 lg:columns-3">
				{#each photos as photo, i}
					<button
						type="button"
						class="group mb-6 block w-full break-inside-avoid text-left focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[#17191a]"
						aria-label="View {photo.title}"
						onclick={() => openFrame(photo)}
					>
						<div class="overflow-hidden bg-[#b9bcbb]" style="aspect-ratio: {photo.ratio};">
							{#if photo.src}
								<img
									src={asset(`${photo.src}`)}
									alt={photo.title}
									loading="lazy"
									class="h-full w-full object-cover"
								/>
							{/if}
						</div>
						<p class="mt-2 flex gap-3 text-sm">
							<span class="underline-offset-4 hover:underline">{photo.title}</span>
						</p>
					</button>
				{/each}
			</div>
		</section>

		<!-- Footer -->
		<footer id="contact" class="mt-20 scroll-mt-6 border-t border-[#17191a] pt-8 pb-10">
			<h2 class="text-2xl font-semibold">Contact</h2>
			<div class="mt-4 flex flex-col gap-1 text-lg">
				<a
					class="inline-flex w-fit items-center gap-2 underline underline-offset-4 hover:text-[#c8321f]"
					href="mailto:gaivenytedarija@gmail.com"
				>
					<Mail class="h-5 w-5" aria-hidden="true" />
					gaivenytedarija@gmail.com
				</a>
				<a
					class="inline-flex w-fit items-center gap-2 underline underline-offset-4 hover:text-[#c8321f]"
					href="https://instagram.com/dariute"
					target="_blank"
					rel="noopener noreferrer"
				>
					<Instagram class="h-5 w-5" aria-hidden="true" />
					dariute
				</a>
			</div>
			<p class="mt-12 text-sm text-[#4a4e50]">© {new Date().getFullYear()} Darija Gaivenyté</p>
		</footer>
	</div>
</div>

<dialog
	bind:this={dialog}
	class="lightbox m-auto max-h-[92vh] max-w-[92vw] bg-transparent p-0"
	onclick={(e) => e.target === dialog && dialog.close()}
	onclose={() => (active = null)}
>
	{#if active}
		<div class="flex flex-col gap-3">
			{#if active.src}
				<img
					src={asset(`${active.src}`)}
					alt={active.title}
					class="max-h-[85vh] max-w-[92vw] object-contain"
				/>
			{:else}
				<div class="w-[min(80vw,40rem)] bg-[#b9bcbb]" style="aspect-ratio: {active.ratio};"></div>
			{/if}
			<div class="flex items-baseline justify-between gap-4 text-sm text-[#d4d6d5]">
				<p>{active.title}</p>
			</div>
		</div>
	{/if}
</dialog>

<style>
	.lightbox[open] {
		animation: fade-in 250ms ease-out;
	}
	.lightbox::backdrop {
		background: rgb(23 25 26 / 0.9);
	}
	.lightbox[open]::backdrop {
		animation: fade-in 250ms ease-out;
	}
	@keyframes fade-in {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.lightbox[open],
		.lightbox[open]::backdrop {
			animation: none;
		}
	}
</style>
