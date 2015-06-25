	{
		defaults: {
			headers: [
				{
					key: "high",
					title: "Dit moet worden gecorrigeerd!",
					color: "red"
				},
				{
					key: "medium",
					title: "Overweeg dit te corrigeren",
					color: "orange"
				},
				{
					key: "done",
					title: "Perfect!",
					color: "#38cc70"
				}
			]
		},		
		checks: [
			{
				name: "typeTokenFrequency",
				hint: "Type token frequency geeft aan hoeveel verschillende woorden er in de tekst gebruikt worden.",
				message: {
					head: "Controleer de type token frequency",
					lower: "Is lager in de paragrafen %p%",
					higher: "Is hoger in de paragrafen %p%",
					equal: ""
				},
				warn: {
					check: 'multiply',
					lower: 2,
					higher: 2,
					equal: false
				},
				combine: true,
				importance: "medium",
				warnings: 0,
				paragraphs: {
					lower: [],
					higher: [],
					equal: []
				},
				activeOn: "typeTokenFrequencyHighlights"
			},
			{
				name: "freqCommonWords",
				hint: "De frequenti veel gebruikte woorden is niet gelijk aan de corpus.",
				message: {
					head: "Controleer het aantal veel voorkomende woorden in de tekst",
					lower: "Te weinig veel voorkomende woorden in %p%",
					higher: "Het aantal veel voorkomende woorden in %p% is relatief hoog",
					equal: ""
				},
				warn: {
					check: "sum",
					lower: 0.1,
					higher: 0.1,
					equal: false
				},
				combine: true,
				importance: "medium",
				warnings: 0,
				paragraphs: {
					lower: [],
					higher: [],
					equal: []
				},
				activeOn: "freqCommonWordsHighlights"
			},
			{
				name: "avgLetters",
				hint: "Het gemiddeld aantal letters per woord is niet gelijk aan het gemiddeld aantal letters per woord in de corpus.",
				message: {
					head: "Controleer gemiddeld aantal letters per woord",
					lower: "De woorden in %p% zijn gemiddeld te kort",
					higher: "De woorden in %p% zijn gemiddeld te lang",
					equal: ""
				},
				warn: {
					check: "sum",
					lower: 1,
					higher: 1,
					equal: false
				},
				combine: true,
				importance: "high",
				warnings: 0,
				paragraphs: {
					lower: [],
					higher: [],
					equal: []
				},
				activeOn: "wordHighlights"
			},
			{
				name: "avgWords",
				hint: "Het aantal woorden per zin is niet gelijk aan de corpus.",
				message: {
					head: "Controleer gemiddeld aantal woorden per zin",
					lower: "In de paragrafen %p% zijn er te weinig woorden per zin.",
					higher: "De volgende paragrafen bevatten te veel woorden per zin: %p%",
					equal: ""
				},
				warn: {
					check: "sum",
					lower: 3,
					higher: 3,
					equal: false
				},
				combine: true,
				importance: "high",
				warnings: 0,
				paragraphs: {
					lower: [],
					higher: [],
					equal: []
				},
				activeOn: "sentenceHighlights"
			}
		]
	};