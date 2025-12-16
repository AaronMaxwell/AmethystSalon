<script>
import { page } from '$app/state'

let state = $state(false)

</script>

<div class="absolute w-full pt-3 sm:pt-5 sm:pt-0 z-10 flex flex-row items-center text-shadow-sm/20 text-shadow-black justify-between sm:px-4.5">
	<a onpointerdown={()=>{state=false}} href="/" class="p-4 sm:pt-10 tracking-tighter sm:tracking-normal font-amethyst text-4xl text-purple-200 sm:p-10 sm:py-12 sm:text-5xl">
		<h1 class="shadow-black drop-shadow-2xl">Amethyst Salon & Spa</h1>
	</a>

	<div class="flex flex-grow flex-row items-center justify-end sm:justify-normal">

		<div class="absolute sm:relative top-0 right-0 flex z-10 transition-all  ease-in-out duration-350 overflow-x-hidden {state? 'pr-4 w-[93vw]' : 'w-[0vw]'} h-[100vh] bg-[#181A1C] flex-row sm:h-min sm:bg-transparent sm:w-full sm:items-center sm:justify-between sm:pl-10 font-lamoric-rowen tracking-wider">


			<div class="flex w-full flex-col sm:flex-row mt-6 sm:mt-0">
				<a onpointerdown={()=>{state=false}} href="/" class="sm:hidden p-4 sm:pt-10 tracking-tighter sm:tracking-normal font-amethyst text-4xl text-purple-200 sm:p-10 sm:py-12 sm:text-5xl">
					<h1 class="shadow-black drop-shadow-2xl">Amethyst Salon & Spa</h1>
				</a>

				{#if page.url.pathname === "/Hair-Services"}
					<a onpointerdown={()=>{state=false}} class="p-5 underline" data-sveltekit-preload-data="hover" href="/Hair-Services">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold">Hair Services</h2>
					</a>
				{:else}
					<a onpointerdown={()=>{state=false}} class="p-5 hover:underline" data-sveltekit-preload-data="hover" href="/Hair-Services">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold text-white">Hair Services</h2>
					</a>
				{/if}

				{#if page.url.pathname === "/Nail-Treatments"}
					<a onpointerdown={()=>{state=false}} class="p-5 underline" data-sveltekit-preload-data="hover" href="/Nail-Treatments">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold">Nail Treatments</h2>
					</a>
				{:else}
					<a onpointerdown={()=>{state=false}} class="p-5 hover:underline" data-sveltekit-preload-data="hover" href="/Nail-Treatments">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold">Nail Treatments</h2>
					</a>
				{/if}

				{#if page.url.pathname === "/Massage-Waxing"}
					<a onpointerdown={()=>{state=false}} class="p-5 underline" data-sveltekit-preload-data="hover" href="/Massage-Waxing">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold text-white">Massage & Waxing</h2>
					</a>
				{:else}
					<a onpointerdown={()=>{state=false}} class="p-5 hover:underline" data-sveltekit-preload-data="hover" href="/Massage-Waxing">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold text-white">Massage & Waxing</h2>
					</a>
				{/if}

				{#if page.url.pathname === "/Facial-Options"}
					<a onpointerdown={()=>{state=false}} class="p-5 underline" data-sveltekit-preload-data="hover" href="/Facial-Options">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold text-white">Facial Options</h2>
					</a>
				{:else}
					<a onpointerdown={()=>{state=false}} class="p-5 hover:underline" data-sveltekit-preload-data="hover" href="/Facial-Options">
						<h2 class="text-2xl whitespace-nowrap sm:text-3xl font-semibold text-white">Facial Options</h2>
					</a>
				{/if}

				{#if page.url.pathname === "/About"}
					<a onpointerdown={()=>{state=false}} class="p-5 sm:h-min sm:ml-20 sm:w-40 sm:border-2 shadow-2xl sm:p-3 pb-2.5 sm:text-center underline" data-sveltekit-preload-data="hover" href="/About">
						<h2 class="text-2xl whitespace-nowrap font-extrabold">About us</h2>
					</a>
				{:else }
					<a onpointerdown={()=>{state=false}} class="p-5 sm:h-min sm:ml-20 sm:w-40 sm:border-2 sm:p-3 pb-2.5 sm:text-center hover:underline" data-sveltekit-preload-data="hover" href="/About">
						<h2 class="text-2xl whitespace-nowrap font-semibold text-white">About us</h2>
					</a>
				{/if}
			</div>

			<div onpointerdown={()=>{state=!state}} class="absolute top-0 right-0 sm:hidden p-4 pr-8 mt-4.5">
				<img class="w-8 h-8" src="/icons/close.svg">
			</div>

		</div>

		<div onpointerdown={()=>{state=!state}} class="px-8 p-4 flex w-full flex-col items-end gap-1 sm:hidden">
			<div class="w-[80%] max-w-8 rounded-2xl border border-white"></div>
			<div class="w-full max-w-10 rounded-2xl border border-white"></div>
			<div class="w-full max-w-10 rounded-2xl border border-white"></div>
		</div>
	</div>
</div>
