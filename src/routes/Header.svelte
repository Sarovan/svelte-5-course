<script>
	let { name, fakeName = 'Mo' } = $props();
</script>

<div>
	<h1>
		{name ? name : 'User'}'s Form
	</h1>
</div>
