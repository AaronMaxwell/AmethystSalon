<script>
	import './layout.css'
	import Footer from '$lib/Footer.svelte'
	import Header from '$lib/Header.svelte'

	let { children } = $props()
</script>

<svelte:head>
	<link rel="icon" href="/favicon.png"/>
</svelte:head>

<Header/>

{@render children()}

<Footer/>