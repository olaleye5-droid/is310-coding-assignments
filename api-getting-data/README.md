# GETting Culture Across APIs: Pokémon

## Project Overview

For this project, I used two different APIs to collect information about Pokémon. I chose Pikachu as my example so I could compare how both APIs share information about the same subject.

The two APIs I used were the Pokémon Wiki (Fandom) API and PokéAPI.

## Research Question

How do two different APIs organize and share information about Pokémon?

## API 1: Pokémon Wiki (Fandom)

**Website:** https://pokemon.fandom.com/

**API:** https://pokemon.fandom.com/api.php

The first API searches the Pokémon Wiki for information about Pikachu.

I used it to find 10 related wiki pages. Some of the results included:

- Pikachu
- Pikachu-family Pokémon
- Ash's Pikachu
- Pokémon Pikachu

This API helps people find information written and organized by the Pokémon fan community.

## API 2: PokéAPI

**Website:** https://pokeapi.co/

**API:** https://pokeapi.co/api/v2/pokemon/pikachu

The second API provides information about individual Pokémon.

I used it to collect information about Pikachu, including its name, height, weight, type, abilities, and stats.

Here are some of the results:

| Information | Result |
|---|---|
| Name | Pikachu |
| Height | 4 |
| Weight | 60 |
| Type | Electric |
| Abilities | Static and Lightning Rod |

## Connecting the Two APIs

I used both APIs to find information about Pikachu.

The Pokémon Wiki API found a page titled "Pikachu," while PokéAPI returned information about Pikachu.

My Python program compared the names and found a match.

I saved the information from both APIs into a file called `pokemon_api_data.json`.

## Comparing the Two APIs

Both APIs provide information about Pokémon, but they do it differently.

**Pokémon Wiki (Fandom):**
- Provides information through wiki pages.
- Includes information created and updated by fans.
- Helps people explore Pokémon-related topics.

**PokéAPI:**
- Provides organized information about Pokémon.
- Includes details like types, abilities, and stats.
- Makes it easier for programmers to use Pokémon information in their projects.

The main difference is that the Pokémon Wiki focuses on information written by the community, while PokéAPI focuses on organized data.

## Files Included

- `getting_culture.py` – Python code that connects to both APIs.
- `pokemon_api_data.json` – Information collected from both APIs.
- `README.md` – Explains the project.

## Tools Used

- Python
- Requests
- JSON

I used Python to connect to both APIs, collect the information, and save the results.

## Limitations

There were a few limitations to this project:

1. I only researched one Pokémon, Pikachu.
2. The Pokémon Wiki API returned page information instead of the full article.
3. The two APIs provide different types of information.
4. The program matches the APIs using Pokémon names, so it may not work for every page.

## Ethical Considerations

I used publicly available information for this assignment. I also included a user-agent when making requests to the Pokémon Wiki API.

I did not try to access private information or bypass any restrictions.

## Conclusion

This project helped me understand how two APIs can provide different types of information about the same subject.

The Pokémon Wiki shares information created by the fan community, while PokéAPI provides organized Pokémon data.

Using both APIs helped me see how the purpose of an API affects the way information is collected and shared.