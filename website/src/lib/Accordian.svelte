<script>
	let state = $state(false)

	let {title, desc, price} = $props()

</script>

<div onpointerdown={()=>{state=!state}} class="font-open-sans select-none w-full border-b pt-1 border-[#444444]">

	<div class="flex flex-row w-full items-center hover:underline cursor-pointer">

		<div class="flex text-2xl py-1 sm:p-2 {state? 'rotate-180' : ''} justify-center items-center transition ease-in-out duration-200">
			<svg class="w-7 h-7 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24">
				<path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="m8 10 4 4 4-4"/>
			</svg>
		</div>

		<h1 class=" text-lg sm:text-xl font-medium px-1.5 sm:px-2">{title}</h1>

		<div class="border-dotted flex-grow pt-3 border-b-[2.5px]"></div>

		<h1 class="text-xl font-medium px-4 no-underline">{price}</h1>

	</div>

	<div class="{state? 'max-h-[100px]' : 'max-h-0'} mt-2 ease-in-out overflow-hidden transition-all duration-400">
		<h1 class="text-base px-4 p-2 pt-0 no-underline">{desc}</h1>
	</div>

</div>