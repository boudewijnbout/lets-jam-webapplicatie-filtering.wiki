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


### Server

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

Door deze code werden de filter opties opgeslagen en konden deze worden gebruikt als waardes om de vragen mee te filteren, zie onderstaande code:

```js
// Get values from filter options
	let filterValues = get(filters);

	const searchTermFiltered = filterValues.search
		? threads.threads.filter((thread) => {
				return thread.name
					.toLowerCase()
					.includes(filterValues.search.toLowerCase());
		  })
		: threads.threads;

	const checkBoxesFiltered =
		filterValues.checkboxes.length === 0
			? searchTermFiltered
			: searchTermFiltered.filter((thread) => {
					const x = filterValues.checkboxes
						.map((checkbox) => {
							return thread.applied_tags.includes(checkbox);
						})
						.every(Boolean);
					return x;
			  });

	// Set filtered threads store
	filteredThreads.set(checkBoxesFiltered);
```

### Client

Op de `client-side` kwam het principe van het filteren van de vragen overeen, maar het werkte net even anders. In plaats van dat ik namelijk SvelteKit form actions moest gebruiken kon ik nu gebruik maken van `on:input`. Dit is een ingebouwde SvelteKit functie die de waarde van een HTML input automatisch kan lezen en veranderen als de eindgebruiker bijvoorbeeld iets typt. 

Zie hieronder een voorbeeld van de zoekbalk, waarbij de waarde van de zoekbalk op de client-side word toegewezen aan de `filters` store door middel van de `on:input` functie:

```html
<script>
    import {enhance} from "$app/forms";
    import {filteredThreads} from "$lib/stores/filteredThreads";
    export let threads;

    // Set client side search store
    function filterThreads(searchQuery) {
        const filteredThreads = threads.filter((thread) => {
            return thread.name.toLowerCase().includes(searchQuery);
        });
        return filteredThreads;
    }
</script>

<form method="POST" action="?/search" use:enhance>
    <input
            type="search"
            name="search"
            on:input={(e) => filteredThreads.set(filterThreads(e.target.value))}
            placeholder="Zoeken..."
    />

    <!-- Submit button	-->
    <button type="submit">Zoek</button>
</form>
```

Op de client kon ik vervolgens net als op de server de filter waardes ophalen vanuit de `filters` store en deze gebruiken om de verschillende vragen (threads) te filteren:

```js
// Stores
    import {filteredThreads} from "$lib/stores/filteredThreads";
    import {filters} from "$lib/stores/filters";

 let threads = get(filteredThreads).length
        ? get(filteredThreads)
        : data.threads.threads;
    filteredThreads.set(threads);

 $: threadsF = $filters.checkboxes.length
       ? $filteredThreads.filter((thread) => {
           const hasEmoji = thread.applied_tags.filter((tag) =>
              $filters.checkboxes.includes(tag)
           );
           if (hasEmoji.length) {
              return thread;
           }
         })
         : $filteredThreads;
```
