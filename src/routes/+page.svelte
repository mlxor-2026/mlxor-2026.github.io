<script>
	import Block from '$lib/components/Block.svelte';
	import GithubIcon from 'virtual:icons/mdi/github';
	import Person from '$lib/components/Person.svelte';
	import NavLink from '$lib/components/NavLink.svelte';
	import Intro from '../content/intro.md';
	import Call from '../content/call.md';
	import PCmembers from '../content/pc-members.md';
	import papers from '$lib/data/papers.json';

	const awardPresentations = [
		{ start: '14:15', end: '14:25', id: 'zIDGD4nf3t' },
		{ start: '14:25', end: '14:35', id: 'CnvAVlZwsp' },
		{ start: '14:35', end: '14:45', id: 'MKSZ4CtkrU' }
	].map((slot) => ({ ...slot, paper: papers.find((paper) => paper.url === 'https://openreview.net/forum?id=' + slot.id) }));
</script>

<svelte:head>
	<title>NeurIPS 2026 — Second Workshop on ML×OR: Mathematical Foundations and Operational Integration of Machine Learning for Uncertainty-Aware Decision-Making</title>
</svelte:head>

<div class="text-lg">
	<div class="flex w-full items-end justify-center font-serif">
		<div class="mx-8 w-full max-w-2xl pt-8 pb-8 text-black md:pt-28">
			<div class="mb-4 text-sm">
				<div class="inline-block rounded-md border border-black px-2 py-1 font-mono">
					NeurIPS 2026 WORKSHOP
				</div>
			</div>
			<div class="inline-block text-4xl"><strong>Second Workshop on ML×OR:</strong><br>Mathematical Foundations and Operational Integration of Machine Learning for Uncertainty-Aware Decision-Making</div>
			<div class="mt-8 flex items-center space-x-2">
				<div class="font-mono text-sm text-gray-500">Supported by</div>
				<div class="text-sm">INFORMS Applied Probability Society</div>
			</div>
			<div class="text-md mt-8 text-gray-800">December 13, 2026</div>
			<div class="mt-2 text-sm text-gray-500">Room C111-112</div>
			<div class="text-sm text-gray-500">Georgia World Congress Center, Atlanta</div>
		</div>
	</div>
	<div
		class="sticky top-0 z-10 my-2 flex w-full items-start justify-center bg-gray-100/70 backdrop-blur-md md:py-1.5"
	>
		<div class="mx-8 w-full max-w-2xl select-none">
			<div
				class="my-2 flex flex-row flex-wrap items-center justify-start font-mono text-sm md:text-base"
			>
				<NavLink href="#schedule">Schedule</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#speakers">Speakers</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#organizers">Organizers & PC Members</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="/papers/">Accepted Papers</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#call">CFP</NavLink>
				<div class="mx-2 text-gray-400">/</div>
				<NavLink href="#sponsors">Sponsors</NavLink>
			</div>
		</div>
	</div>

	<Block padding="py-8" class="md:text-justify">
		<Intro />
	</Block>

	<Block>
		<h1 class="mb-6 text-2xl font-bold" id="schedule">Schedule</h1>
		<div class="mb-6 text-base md:text-justify">
			<p>
				<strong>Location:</strong> Room C111-112, Georgia World Congress Center, Atlanta
			</p>
		</div>
		<div>
			<table class="w-full border-collapse border border-gray-300 text-sm">
				<thead>
					<tr class="bg-gray-100">
						<th class="border border-gray-300 px-4 py-2 text-left whitespace-nowrap">Time</th>
						<th class="w-full border border-gray-300 px-4 py-2 text-left">Event</th>
					</tr>
				</thead>
				<tbody>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:00 &ndash; 8:20</td>
						<td class="w-full border border-gray-300 px-4 py-2">Morning Coffee (and Poster Setup)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:20 &ndash; 8:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">Introduction and Opening Remarks</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">8:30 &ndash; 9:00</td>
						<td class="w-full border border-gray-300 px-4 py-2"><strong>Keynote Talk 1:</strong> <a href="https://neurips.cc/virtual/2026/178431" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">LLMs and Operations Research: A Two-Way Transformation</a><br>Speaker: David Simchi-Levi (MIT / Purdue)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">9:00 &ndash; 10:00</td>
						<td class="w-full border border-gray-300 px-4 py-2"><strong>Poster Session 1</strong> (Paper ID 2-118)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:00 &ndash; 10:30</td>
						<td class="w-full border border-gray-300 px-4 py-2">Coffee Break (and Poster Setup)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">10:30 &ndash; 11:00</td>
						<td class="w-full border border-gray-300 px-4 py-2"><strong>Keynote Talk 2:</strong> <a href="https://neurips.cc/virtual/2026/178436" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">Estimating the Value of Personalization</a><br>Speaker: Emma Brunskill (Stanford)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">11:00 &ndash; 11:45</td>
						<td class="w-full border border-gray-300 px-4 py-2"><a href="https://neurips.cc/virtual/2026/loc/atlanta/178438" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black"><strong>Panel Discussion 1</strong></a>: Research directions, practices and impacts in MLxOR<br>Moderator: Enlu Zhou (Georgia Tech)<br>Panels: Andrew Daw (USC), Katya Scheinberg (Georgia Tech), Linwei Xin (Cornell), Lei Ying (University of Michigan)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">11:45 &ndash; 12:45</td>
						<td class="w-full border border-gray-300 px-4 py-2">Lunch Break (and Poster Setup)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">12:45 &ndash; 13:45</td>
						<td class="w-full border border-gray-300 px-4 py-2"><strong>Poster Session 2</strong> (Paper ID 119-202)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">13:45 &ndash; 14:15</td>
						<td class="w-full border border-gray-300 px-4 py-2"><strong>Keynote Talk 3:</strong> <a href="https://neurips.cc/virtual/2026/loc/atlanta/178449" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">How Do You Grade an AI Scientist? Agent Evaluation from Adaptive Experiments</a><br>Speaker: Nathan Kallus (Netflix / Cornell)</td>
					</tr>
					{#each awardPresentations as { start, end, paper }}
						<tr class="odd:bg-white even:bg-gray-50">
							<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">{start} &ndash; {end}</td>
							<td class="w-full border border-gray-300 px-4 py-2">
								<strong>Paper Award:</strong>
								<a href={paper.url} class="underline underline-offset-4 hover:text-black">{paper.title}</a><br>
								{paper.authors.join(', ')}
							</td>
						</tr>
					{/each}
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">14:45 &ndash; 15:15</td>
						<td class="w-full border border-gray-300 px-4 py-2">Coffee Break (and Poster Setup)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">15:15 &ndash; 16:15</td>
						<td class="w-full border border-gray-300 px-4 py-2"><strong>Poster Session 3</strong> (Paper ID 203-297)</td>
					</tr>
					<tr class="odd:bg-white even:bg-gray-50">
						<td class="border border-gray-300 px-4 py-2 whitespace-nowrap">16:15 &ndash; 17:00</td>
						<td class="w-full border border-gray-300 px-4 py-2"><a href="https://neurips.cc/virtual/2026/178449" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black"><strong>Panel Discussion 2</strong></a>: The future of OR in the AI era<br>Moderator: Min-hwan Oh (Seoul National University)<br>Panels: Erick Delage (HEC Montréal), David Shmoys (Cornell), Yao Xie (Georgia Tech), Assaf Zeevi (Columbia)</td>
					</tr>
				</tbody>
			</table>
		</div>
		<div class="mt-4 text-sm text-gray-600 italic">
			<p>The schedule is subject to change.</p>
		</div>
	</Block>

	<Block padding="pb-4">
		<h1 class="mb-4 text-2xl font-bold" id="speakers">Speakers & Panelists</h1>
		<p class="text-base text-gray-600">The following speakers and panelists are confirmed so far.</p>
	</Block>
	<Block>
		<div class="flex flex-col items-center justify-center">
			<div class="flex flex-wrap justify-center">
			<Person
				name="Emma Brunskill"
				affiliation="Stanford University"
				link="https://cs.stanford.edu/people/ebrun/"
				image="./imgs/emma.jpg"
			></Person>
			<Person
				name="Andrew Daw"
				affiliation="University of Southern California"
				link="https://www.marshall.usc.edu/personnel/andrew-daw"
				image="./imgs/andrew-daw.jpg"
			></Person>
			<Person
				name="Erick Delage"
				affiliation="HEC Montréal"
				link="https://tintin.hec.ca/pages/erick.delage/"
				image="./imgs/erick-delage.jpg"
			></Person>
			<Person
				name="Nathan Kallus"
				affiliation="Netflix / Cornell University"
				link="https://nathankallus.com/"
				image="./imgs/nathan.jpg"
			></Person>
			<Person
				name="Katya Scheinberg"
				affiliation="Georgia Institute of Technology"
				link="https://www.isye.gatech.edu/users/katya-scheinberg"
				image="./imgs/katya-scheinberg.jpg"
			></Person>
			<Person
				name="David Shmoys"
				affiliation="Cornell University"
				link="https://people.orie.cornell.edu/shmoys/"
				image="./imgs/david.jpg"
			></Person>
			<Person
				name="David<br>Simchi-Levi"
				affiliation="MIT / Purdue University"
				link="https://slevi1.mit.edu/"
				image="./imgs/Simchi-Levi.jpg"
			></Person>
			<Person
				name="Yao Xie"
				affiliation="Georgia Institute of Technology"
				link="https://www2.isye.gatech.edu/~yxie77"
				image="/imgs/Yao_Xie.jpg"
				position="top"
			></Person>
			<Person
				name="Linwei Xin"
				affiliation="Cornell University"
				link="https://xin.engineering.cornell.edu/"
				image="./imgs/LinweiXin.jpg"
			></Person>
			<Person
				name="Lei Ying"
				affiliation="University of Michigan"
				link="https://leiying.engin.umich.edu/"
				image="./imgs/Ying_Lei.jpg"
			></Person>
			<Person
				name="Assaf Zeevi"
				affiliation="Columbia University"
				link="https://business.columbia.edu/faculty/people/assaf-zeevi"
				image="./imgs/assaf.jpg"
			></Person>
			</div>
		</div>
	</Block>

	<Block padding="pb-4">
		<h1 class="mb-4 text-2xl font-bold" id="organizers">Organizers</h1>
	</Block>
	<Block>
		<div class="flex flex-col items-center justify-center">
			<div class="flex flex-wrap justify-center">
			<Person
				name="Minshuo Chen"
				affiliation="Northwestern University"
				link="https://minshuochen.github.io/"
				image="./imgs/chen-minshuo.jpg"
			></Person>
			<Person
				name="Jing Dong"
				affiliation="Columbia University"
				link="https://www.columbia.edu/~jd2736"
				image="./imgs/jingdong.jpg"
			></Person>
			<Person
				name="Henry Lam"
				affiliation="Columbia University"
				link="https://www.engineering.columbia.edu/faculty-staff/directory/henry-lam"
				image="./imgs/henry-lam.jpg"
			></Person>
			<Person
				name="Karthyek Murthy"
				affiliation="University of Southern California"
				link="https://sites.google.com/site/karthyekswebpage/"
				image="./imgs/karthyek.jpg"
				position="top"
			></Person>
			<Person
				name="Min-hwan Oh"
				affiliation="Seoul National University"
				link="https://minoh.io/"
				image="./imgs/mho.webp"
			></Person>
			<Person
				name="Devavrat Shah"
				affiliation="MIT"
				link="https://devavrat.mit.edu/"
				image="./imgs/DevavratShah.jpg"
			></Person>
			<Person
				name="Renyuan Xu"
				affiliation="Stanford University"
				link="https://renyuanxu.github.io/"
				image="./imgs/renyuan.jpg"
			></Person>
			<Person
				name="Enlu Zhou"
				affiliation="Georgia Institute of Technology"
				link="https://www.enluzhou.gatech.edu/"
				image="./imgs/Enlu.jpg"
			></Person>
			</div>
		</div>
	</Block>

	<Block padding="pb-4">
		<h1 class="mb-4 text-2xl font-bold" id="program_committee">Program Committee Members</h1>
		<div class="text-base">
			<PCmembers />
		</div>
	</Block>

	<Block>
		<h1 class="mb-6 text-2xl font-bold" id="papers">Accepted Papers</h1>
		<p class="text-base text-gray-600">
			<a href="/papers/" class="underline underline-offset-4 hover:text-black">View all accepted papers.</a>
		</p>
	</Block>

	<Block>
		<h1 class="mb-6 text-2xl font-bold" id="call">Call for Papers</h1>
		<div class="md:text-justify">
			<Call />
		</div>
	</Block>

	<Block>
		<h1 class="mb-6 text-2xl font-bold" id="sponsors">Sponsors</h1>
		<p class="mb-8 text-base text-700">
			We are grateful for the sponsorships from <a href="https://connect.informs.org/aps/home" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">INFORMS Applied Probability Society</a>, <a href="https://connect.informs.org/simulation/home" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">INFORMS Simulation Society</a>, <a href="https://www.columbia.edu/" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">Columbia University</a> and <a href="https://point72.com/cubist/" target="_blank" rel="noreferrer" class="underline underline-offset-4 hover:text-black">Point72/Cubist</a>.
		</p>
		<div class="mt-8 flex flex-col items-center justify-center gap-8 md:gap-10">
			<a href="https://connect.informs.org/aps/home" target="_blank" rel="noreferrer" class="flex items-center justify-center">
				<img src="./imgs/INFORMS_APS.png" alt="INFORMS Applied Probability Society" class="h-22 w-auto max-w-full object-contain" />
			</a>
			<a href="https://connect.informs.org/simulation/home" target="_blank" rel="noreferrer" class="flex items-center justify-center">
				<img src="./imgs/Simulation.png" alt="INFORMS Simulation Society" class="h-19 w-auto max-w-full object-contain" />
			</a>
			<a href="https://www.columbia.edu/" target="_blank" rel="noreferrer" class="flex items-center justify-center">
				<img src="./imgs/Columbia.png" alt="Columbia University" class="h-16 w-auto max-w-full object-contain" />
			</a>
			<a href="https://point72.com/cubist/" target="_blank" rel="noreferrer" class="flex items-center justify-center">
				<img src="./imgs/icml-2021-cubist-systematic-strategies.png" alt="Point72 / Cubist Systematic Strategies" class="h-28 w-auto max-w-full object-contain" />
			</a>
		</div>
	</Block>

	<div class="mt-8 flex w-full justify-center bg-gray-100 pt-4 font-sans">
		<div class="mx-8 w-full max-w-3xl">
			<div class="flex w-full flex-col items-center justify-start">
				<div class="mt-4 mb-8 text-2xl text-gray-500">
					<a
						href="https://github.com/mlxor-2026/mlxor-2026.github.io"
						target="_blank"
						rel="noreferrer"
						class="mr-2"
					>
						<GithubIcon class="inline-block hover:text-black" />
					</a>
				</div>
			</div>
			<div class="mb-24 text-sm text-gray-600">
				This website is licensed under a <a
					class="underline"
					href="http://creativecommons.org/licenses/by-sa/4.0/"
					target="_blank"
					rel="noreferrer">Creative Commons Attribution-ShareAlike 4.0 International License</a
				>
				and is based on the
				<a class="underline" href="https://leela-interp.github.io/" target="_blank" rel="noreferrer"
					>Leela Interp</a
				> project. That means you're free to borrow the source code of this website with attribution.
			</div>
		</div>
	</div>
</div>
