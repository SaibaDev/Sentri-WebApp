<script>
	let url = '';

	function analyzeURL() {
		console.log("Analyzing:", url);
	}
</script>

<div class="flex flex-col items-center justify-center min-h-[70vh]">

	<div class="bg-white/10 backdrop-blur-md p-20 rounded-xl shadow-xl w-full max-w-3xl text-center">

		<h1 class="text-5xl font-bold mb-10 text-black font-mono	">
			Website Analysis Tool
		</h1>

		<input
			type="text"
			placeholder="Enter your URL or Domain here"
			bind:value={url}
			class="w-full p-4 text-lg rounded-lg border border-gray-300 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-400 mb-6"
		/>

		<button
			on:click={analyzeURL}
			class="px-8 py-3 bg-blue-600 text-white rounded-lg text-lg hover:bg-blue-700 transition"
		>
			Analyze URL
		</button>

	</div>

</div>