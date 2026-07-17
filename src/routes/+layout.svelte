<script lang="ts">
	import './layout.css';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Roboto:wght@700&display=swap"
		rel="stylesheet"
	/>
	<meta name="description" content="Banana Earth: Building the world's first circular banana economy. We help farmers earn more, eliminate banana waste, and create sustainable products." />
	<meta name="keywords" content="banana, circular economy, sustainable farming, zero waste, farmers, agriculture, sustainability" />
	<meta name="author" content="Banana Earth" />
	
	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:title" content="Banana Earth - Every Banana. Zero Waste. Stronger Farmers." />
	<meta property="og:description" content="Building the world's first circular banana economy. We help farmers earn more, eliminate banana waste, and create sustainable products." />
	<meta property="og:image" content="/banana_splash.png" />
	
	<!-- Twitter -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="Banana Earth - Every Banana. Zero Waste. Stronger Farmers." />
	<meta name="twitter:description" content="Building the world's first circular banana economy. We help farmers earn more, eliminate banana waste, and create sustainable products." />
	<meta name="twitter:image" content="/banana_splash.png" />
	
	<!-- Canonical URL -->
	<link rel="canonical" href="https://bananaearth.com" />
	
	<title>Banana Earth - Every Banana. Zero Waste. Stronger Farmers.</title>
</svelte:head>

{@render children()}
