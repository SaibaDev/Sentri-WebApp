<script>
	let url = '';

	function analyzeURL() {
		console.log("Analyzing:", url);
	}
</script>

<div class="flex flex-col items-center justify-center min-h-[70vh]">

	<h1 class="text-5xl font-bold mb-8 text-slate-800">
		Website Analysis Tool
	</h1>

	<input
		type="text"
		placeholder="Enter your URL or Domain here"
		bind:value={url}
		class="w-full max-w-xl p-4 text-lg rounded-lg border border-gray-300 shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-400"
	/>

	<button
		on:click={analyzeURL}
		class="mt-6 px-8 py-3 bg-blue-600 text-white rounded-lg text-lg hover:bg-blue-700 transition"
	>
		Analyze URL
	</button>

</div>