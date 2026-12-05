<script lang="ts">
	import { Separator } from '$lib/components/ui/separator/index.js';
	import Github from '$lib/icons/Github.svelte';
	import LinkedIn from '$lib/icons/LinkedIn.svelte';
	import X from '$lib/icons/X.svelte';
	import Mail from '$lib/icons/Mail.svelte';
	import { SITE } from '$lib/config.js';
	import A from './blog/mdsvex/a.svelte';
</script>

<svelte:head>
	<title>{SITE.name}</title>
	<meta property="og:url" content={SITE.url} />
	<meta property="og:title" content={SITE.name} />
	<meta property="og:description" content={SITE.description} />
	<meta property="og:type" content="profile" />
	<meta property="profile:first_name" content={SITE.owner.firstName} />
	<meta property="profile:last_name" content={SITE.owner.lastName} />
	<meta property="profile:username" content={SITE.owner.username} />
</svelte:head>

<div class="py-10">

	<!-- Profile header -->
	<div class="flex flex-col sm:flex-row items-start gap-6 sm:gap-8 mb-8">
		<div class="group relative w-24 h-24 sm:w-28 sm:h-28 rounded-full bg-white shrink-0 overflow-hidden">
			<!-- Casual shot (default) crossfades to the formal one on hover -->
			<img
				src="/charles.png"
				alt={SITE.owner.name}
				class="absolute inset-0 h-full w-full object-contain object-top transition-opacity duration-300"
			/>
			<!-- <img
				src="/charles_formal.jpg"
				alt={SITE.owner.name}
				aria-hidden="true"
				class="absolute inset-0 h-full w-full object-contain object-top opacity-0 transition-opacity duration-300 group-hover:opacity-100"
			/> -->
		</div>
		<div class="flex flex-col gap-1.5 sm:pt-1">
			<h1 class="text-3xl font-display font-semibold text-foreground">{SITE.owner.name}</h1>
			<p class="text-sm text-muted-foreground">CS and Math at UBC</p>
			<div class="flex items-center gap-3.5 mt-1.5">
				<a href="/redirect/github" aria-label="GitHub" class="text-muted-foreground hover:text-foreground transition-colors">
					<Github size={18} />
				</a>
				<a href="/redirect/x" aria-label="X" class="text-muted-foreground hover:text-foreground transition-colors">
					<X size={18} />
				</a>
				<a href="/redirect/linkedin" aria-label="LinkedIn" class="text-muted-foreground hover:text-foreground transition-colors">
					<LinkedIn size={18} />
				</a>
				<a href="/redirect/email" aria-label="Email" class="text-muted-foreground hover:text-foreground transition-colors">
					<Mail size={18} />
				</a>
			</div>
		</div>
	</div>

	<Separator class="mb-8" />

	<!-- Bio -->
	<div class="space-y-5 text-[0.925rem] leading-relaxed text-muted-foreground">
		<p>
			Hi! I'm <span class="text-foreground font-medium">Charles</span>, an undergrad at the
			<a href="https://ubc.ca" class="text-foreground underline underline-offset-4 decoration-border hover:decoration-foreground transition-colors">University of British Columbia</a>
			studying
			<a href="https://you.ubc.ca/ubc_programs/computer-science-vancouver-bsc/" class="text-foreground underline underline-offset-4 decoration-border hover:decoration-foreground transition-colors">Computer Science</a>
			and
			<a href="https://you.ubc.ca/ubc_programs/mathematics-vancouver-bsc/" class="text-foreground underline underline-offset-4 decoration-border hover:decoration-foreground transition-colors">Mathematics</a>.
		</p>
		<p>
            I'm currently working as a Machine Learning Research Intern on the LLMs and Reasoning team at <a href="https://github.com/huawei-noah" class="text-foreground underline underline-offset-4 decoration-border hover:decoration-foreground transition-colors">Noah's Ark Lab</a>, where I'm improving looped transformer architectures for few-shot reasoning.
		</p>
        <p>
            I'm also working in an extremal combinatorics research group under <a href="https://sites.google.com/view/gabrielcurrier" class="text-foreground underline underline-offset-4 decoration-border hover:decoration-foreground transition-colors">Dr. Gabriel Currier</a>, where we're proving extensions of Erdős–Ko–Rado type intersection theorems.
		</p>
        <p>
            As a hobby I compete in programming competitions. In 2025-2026 I qualified for the <a href="https://icpc.cs.ubc.ca/team#2026" class="text-foreground underline underline-offset-4 decoration-border hover:decoration-foreground transition-colors">ICPC World Finals</a> with the UBC team. I also enjoy running, photography and chess, at a casual level.
		</p>
	</div>

</div>
