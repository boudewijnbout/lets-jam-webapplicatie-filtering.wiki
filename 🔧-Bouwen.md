Ik begon met de bouwfase binnen dit project door de git repository te clonen en hierin een basis SvelteKit project op te zetten, zodat ik een leeg project had waarin ik kon gaan bouwen.

Voordat ik daadwerkelijk begon met het schrijven van code maakte ik twee `JSON` bestanden aan genaamd: `threads.json` en `tags.json`. Dit deed ik om de data van een REST API te simuleren en ook omdat de daadwerkelijke data die gebruikt werd in het FDND Stack project 1:1 overeenkomt met de data in deze genoemde JSON bestanden.

## ❓ Vragen overzicht

Ik begon met het maken van een overzicht waarin alle vragen vanuit threads.json ingeladen en getoond worden. Het ophalen van de data was gelukkig voor mij niet heel erg lastig en had ik snel klaar. Het was nog wel een kleine uitdaging om de `tags` ook te tonen die bij een specifieke vraag horen, maar dit kon ik gelukkig overnemen vanuit de FDND-Stack applicatie, aangezien ik dat hierin al had gedaan. 

Nadat ik de data had opgehaald maakte ik een kleine component waarin ik de data kon tonen. Eigenlijk was dit niets meer dan een HTML `article` waarin de naam en categorie van de vraag werden getoond.

Zie hieronder een code voorbeeld voor het ophalen van de vragen data:

```js
// Get all questions
export const load = async ({ fetch }) => {
	const [threadsReq, tagsReq] = await Promise.all([
		fetch("/threads.json"),
		fetch("/tags.json"),
	]);

	const threads = await threadsReq.json();
	const tags = await tagsReq.json();

	return {
		threads,
		tags,
	};
};
```

Zie hieronder een code voorbeeld van het component waarin de data van de vragen word getoond:

```html
<script>
	export let name;
	export let tags;
</script>

<div>
	<h2>{name}</h2>

	<ul>
		{#each tags as tag}
			<li>{`${tag.emoji} ${tag.name}`}</li>
		{/each}
	</ul>
</div>
```

Nadat ik een overzicht had van alle vragen maakte ik ook nog een component voor de verschillende filters en maakte ik nog een component voor de zoekbalk om specifieke vragen te zoeken op naam.

## 🚀 Filter logica

Het moeilijkste van deze applicatie was het schrijven van alle filter logica die nog was voor het filteren van vragen. Ik maakte het mijzelf extra moeilijk door code te schrijven die zowel op de client-side als op de server-side werkte, oftewel `Progressive Enhancement`. 

Ik begon met het maken van twee SvelteKit stores, genaamd: `filters` en `filteredThreads` in filters worden alle filter opties opgeslagen en in filteredThreads worden de vragen opgeslagen, nadat deze zijn gefilterd. Nadat ik deze stores had gemaakt begon ik met het maken van de logica voor het filteren op de `server-side`. Dit deed ik door gebruik te maken van SvelteKits ingebouwde form actions.

Zie hieronder een code voorbeeld waarin de waarde van de verschillende filter methodes op de server word opgehaald en in de `filters` store word opgeslagen:

```js
export const actions = {
	// Search bar handling
	search: async ({ request }) => {
		const formData = await request.formData();
		const searchQuery = formData.get("search");

		// Update store with search query
		filters.update((values) => {
			return {
				...values,
				search: searchQuery,
			};
		});
	},

	// Checkbox filter handeling
	checkboxFilter: async ({ request }) => {
		const formData = await request.formData();
		const checkboxesValue = formData.getAll("checkbox");

		// Update store value with selected checkboxes
		filters.update((values) => {
			return {
				...values,
				checkboxes: checkboxesValue,
			};
		});
	},

	// Sorting handling
	sort: async ({ request }) => {
		const formData = await request.formData();
		const sortValue = formData.get("sort");

		filters.update((values) => {
			return {
				...values,
				sortBy: sortValue,
			};
		});
	},
};
```