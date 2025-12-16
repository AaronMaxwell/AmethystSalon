
<div class="relative z-0 flex min-h-[100vh] min-w-full flex-col overflow-x-hidden bg-black">

	<!-- Center text -->
	<div class="absolute flex aspect-[1366/582] w-full flex-col items-center justify-center text-white">
		<div class="p-5 mt-38 sm:mt-20 flex flex-col items-center justify-center gap-1 sm:gap-4 rounded-sm sm:p-10 font-open-sans shadow-red-900 backdrop-blur-md">
			<h2 class=" border-b-2 text-center font-lamoric-rowen text-lg sm:text-5xl font-bold">Text us to reserve your appointment</h2>

			<address class="text- flex flex-col text-center items-center justify-center sm:gap-2 sm:text-3xl not-italic">
				618 Maryville Hwy, Seymour, TN 37865
				<a class="" href="tel:+1-865-748-2524">(865) 748-2524</a>
			</address>
		</div>
	</div>

	<!-- Video Background & darkening overlay -->
	<div class="absolute top-0 -z-10 h-[50vh] w-full bg-black opacity-30 sm:h-[100vh]"></div>
	<video
		class="absolute top-0 left-0 -z-20 mt-0 aspect-[1366/582] h-[50vh] w-full object-cover p-0 sm:h-[100vh]"
		loop
		muted
		autoplay
		src="/videos/pure_lux.mp4"
	></video>

	<!-- Inline Content Spacer -->
	<div class="h-[50vh] sm:h-[100vh]"></div>

	<!--Welcome Section-->
	<div class="flex flex-col items-center justify-center bg-[#282727] text-white">
		<h3 class="mx-2 my-10 mb-0 text-center font-lamoric-rowen text-4xl font-bold tracking-wide sm:my-20 sm:mb-0 sm:text-6xl">Welcome To Amethyst</h3>
		<h3 class="p-6 sm:p-10 text-center font-open-sans text-sm tracking-wider uppercase sm:text-xl">Discover our Salon & Spa services in Seymour</h3>

		<!--Image Gallery + Introduction-->
		<div class="flex flex-col pb-5 sm:pb-0 sm:flex-row sm:mt-10 sm:px-52">

			<div class="flex basis-3/6 flex-col p-5 sm:p-10 gap-12 justify-between">

				<img class="aspect-[4/3] object-cover" src="/images/2.webp">

				<p class="text-lg font-open-sans">
					Amethyst Salon & Spa is the ultimate destination for those seeking the finest salon and spa services in Seymour. Our luxurious retreat offers an oasis for women and men to indulge in an elevated experience of relaxation and rejuvenation, away from the stresses of everyday life.
				</p>
			</div>

			<div class="flex basis-3/6 flex-col-reverse sm:flex-col p-5 sm:p-10 gap-12 justify-between">

				<p class="text-lg font-open-sans">
					Welcome to Amethyst Salon & Spa in Seymour, where we offer a comprehensive range of spa and hair salon services. Our goal is to provide an unparalleled experience of relaxation and beauty. Whether you’re looking for a soothing massage, a trendy haircut, or advanced cosmetic treatments, our expert team is here to meet your needs
				</p>

				<img class="aspect-[4/3] object-cover" src="/images/3.jpg">

			</div>

		</div>

	</div>
</div>
