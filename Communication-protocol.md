	{
		"info": [
			{
				"id": "Connection ID/key",
				"name": "Etherpad pad name"
			}
		],
		"overall": [
			{
				"avi-score": "45",
				"analytics": {
					"total-words": "10455",
					"paragraphs": "2",
					"average-sentence": "10"
				}
			}	
		],
		"text": [
			{
				"paragraph": "Lorem ipsum dolor sit amet",
				"avi-score": "40",
				"analytics": {
					"total-words": "5000",
					"average-sentence": "8"
				},
				"changed": "TRUE"
			},
			{
				"paragraph": "Tweede lorem ipsum paragraaf",
				"avi-score": "50",
				"analytics": {
					"total-words": "5455",
					"average-sentence": "12"
				},
				"changed": "FALSE"
			}
		]
	}

The communication protocol is written in JSON. At this moment it consists of three main objects:

* info: basic info for authentication
* overall: overall analysis for the text
* text: content per paragraph and analysis for each paragraph

