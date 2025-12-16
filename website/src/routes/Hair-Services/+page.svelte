<script>
	import Accordian from '$lib/Accordian.svelte'
</script>
<div class="absolute top-0 -z-10 h-[50vh] w-full bg-black opacity-30 sm:h-[80vh]"></div>
<video
	class="absolute top-0 left-0 -z-20 mt-0 aspect-[1366/582] h-[50vh] w-full object-cover p-0 sm:h-[80vh]"
	loop
	muted
	autoplay
	src="/videos/hair.mp4"
></video>

<!-- Inline Content Spacer -->
<div class="h-[50vh] sm:h-[80vh]"></div>



<!-- Main content -->
<div class="flex flex-col w-full text-white bg-[#282727] sm:px-52">

	<h3 class="mx-2 my-10 mb-0 text-center font-lamoric-rowen text-4xl font-bold tracking-wide sm:my-20 sm:mb-0 sm:text-6xl">Our Hair Services</h3>

	<!-- Anchor Links -->
	<div class="p-6 sm:p-10 pt-0 sm:pb-0 text-center font-open-sans text-sm tracking-wider uppercase sm:text-xl">
		<a href="/Hair-Services#style">Haircut & Style</a> |
		<a href="/Hair-Services#color">Color & Treatments</a>
	</div>


	<section id="style" class="flex flex-col sm:flex-row w-full sm:gap-20 pt-5 sm:pt-20">
		<img class="aspect-square object-cover basis-1/2" src="/images/2.webp">
		<div class="flex flex-col basis-1/2 mx-6">
			<h2 class="text-3xl sm:text-5xl font-bold font-lamoric-rowen py-8">Haircut & Style</h2>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
		</div>
	</section>

	<section id="color" class="flex flex-col-reverse sm:flex-row w-full sm:gap-20 pt-10 sm:pt-20">
		<div class="flex flex-col basis-1/2 mx-6">
			<h2 class="text-3xl sm:text-5xl font-bold font-lamoric-rowen py-8">Color & Treatments</h2>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
			<Accordian title="Haircut Name" desc="description here" price="$23"/>
		</div>
		<img class="aspect-square object-cover basis-1/2" src="/images/2.webp">
	</section>

	<section id="call-to-action" class="flex flex-col pt-5 mx-6 sm:pt-20 sm:w-[50%]">

		<h2 class="text-3xl sm:text-5xl font-bold font-lamoric-rowen tracking-wider py-8 pb-0">Contact our Seymour Hair Salon Today</h2>
		<p class="pt-4 sm:pt-8 p-2 text-base sm:text-lg font-open-sans">
			Ready to love your look? Contact our Seymour hair salon and experience attentive service, elevated technique, and a comfortable boutique setting. As a leading hair salon in Seymour TN, we begin every visit with a thoughtful consultation to understand your goals, hair history, and lifestyle. From shaping and styling to healthy maintenance, our team blends artistry with precision so your result feels effortless day after day. Clients searching for Seymour hair salons or comparing salons in Seymour TN appreciate our commitment to quality, premium products, and clear guidance for at-home care. Whether you’re planning a seasonal refresh or a signature haircut in Seymour, our stylists craft shapes that suit your features and highlight your personal style.
		</p>
		<p class="pb-8 p-2 text-base sm:text-lg font-open-sans">
			Contact us to reserve an appointment at your convenience. As one of the most trusted hair salons in Seymour TN guests recommend, we pair modern techniques with the thoughtful service you expect from a premier hairdresser salon. If you’re seeking a meticulous haircut in Seymour, prefer quick maintenance haircuts Seymour, or want the expertise of a hair cutting specialist, our team delivers refined results with a focus on health and longevity. We’re proud to be part of the community of Tennessee hair salons and to stand out among discerning clients comparing hair salons in Tennessee for professionalism and consistency. Choose Amethyst when you want a polished finish from a true beauty salon Seymour destination, an inviting hair salon where every detail supports confidence, comfort, and gorgeous hair. Call today to secure your time, ask questions, or get stylist recommendations tailored to your needs. Your path to healthier, more radiant hair starts with a conversation; we’re here to make it easy, enjoyable, and unmistakably you.
		</p>
	</section>

</div>

