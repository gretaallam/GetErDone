<script>
	import favicon from '#lib/assets/favicon.svg';
	import '../app.css';
	let { children } = $props();
</script>

<svelte:head>
	<title>Get Er Done!</title>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
  	<link rel="preconnect" href="https://fonts.gstatic.com"/>
  	<link href="https://fonts.googleapis.com/css2?family=Rye&family=Roboto+Slab:wght@400;500;600;700&display=swap" rel="stylesheet" />
</svelte:head>

{@render children()}
