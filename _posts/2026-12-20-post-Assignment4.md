---
title: "Assignment 4"
categories:
  - Blog
header:
  teaser: 
tags: /assets/images/vina.jpeg
  - assignment
---

# Background & Expectations

In Assignment 1, I wrote about the journey I took in Chile from Santiago, the capital, to Puerto Montt, in the south, and explored the railway station history of the country. For this assignment, I decided to explore the origin of the names of our cities. I used the same GeoNames data and, with the help of an LLM, matched the names to etymologies found in a 1918 Chilean etymological glossary. This article explores which languages the names of Chile's towns come from, and how that changes from north to south.

I expected the answer to follow Chile's history. The far north was part of the Andean world long before it became Chilean, so I thought Aymara and Quechua names would lead there. Further south, I expected Mapudungun to take over, until Spanish became the main language of names in the far south and in the biggest cities.

# Background Research

Memoria Chilena, the research site of the Biblioteca Nacional, describes the same pattern I expected: names from Kunza, Quechua, and Aymara in the north, Quechua and Mapudungun in the center, Mapudungun in the south, and some Selk'nam in the far south [(Memoria Chilena, n.d.)](https://www.memoriachilena.gob.cl/602/w3-article-545957.html). Diaguitas were also an important Indigenous group in Chile. However, their language, Kakán, is one of the most difficult to map, given that most of the words proposed as Kakán—the language usually linked to the Diaguita—are actually Quechua, Mapudungun, or even Spanish [(Carvajal Lazo, n.d.)](https://toponimianortechico.com/otras_publicaciones/%C2%BFEs%20el%20kak%C3%A1n%20la%20lengua%20de%20los%20diaguitas.pdf).

My main historical source was Pedro Armengol Valenzuela's *Glosario etimológico* (1918–1919), two volumes I found on Memoria Chilena that trace the origin of thousands of Chilean words and place names. However, the glossary comes from the same period as Rodolfo Lenz's dictionary, which can be read as part of the Chilean state's project to subjugate the Mapuche. Some of Valenzuela's meanings are also clearly folk etymologies. Therefore, I only use his work for tracing the language of city names.

Layer controls and popups fit my data best, since readers can turn each language on and off and click a town to see where its name comes from. I decided against marker clustering, because a numbered bubble would hide the mix of languages, which is the whole point of the map.

<img src="{{ site.baseurl }}/assets/images/A4_valenzuela.png"
alt="A page from Pedro Armengol Valenzuela's Glosario etimológico showing the entry for a Chilean place name"
style="max-width: 100%; height: auto; display: block; margin: 0 auto;">
<p style="text-align: center; font-style: italic; color: gray;">Figure 1. A page from Valenzuela's <em>Glosario etimológico</em> (1918–1919). Source: Memoria Chilena, Biblioteca Nacional de Chile.</p>

# Exploring the Data

The Chile file has 46,467 rows, but only 382 populated places have a population figure. I explored the data with Claude, which ran the counts on the file, while I made the decisions about scope. I wanted to cover as much as I could, so I kept every town with a population, which left 377 after removing four duplicates and Hanga Roa, on Rapa Nui, to keep the map on the mainland. I then added 62 *comunas*, or municipalities, that had no town on the list, 25 of them in the Santiago Metropolitan Region. That gave me 439 places.

Each name got one of my categories: Spanish, Mapudungun, Quechua, Aymara, Diaguita, Mixed (a Spanish word joined to an Indigenous name, like San Pedro de Atacama), and a small "Other Indigenous" group for Kunza, Tehuelche, and Selk'nam. I decided not to have an "uncertain" category. Instead, when sources disagreed, I asked the LLM to categorize the city according to a modern source first, then Valenzuela, and otherwise the usual language of the area. Of the 234 Indigenous and Mixed labels, 182 come from Valenzuela, 12 from modern sources, and 40 still have no source.

The data on GeoNames is still outdated, so the population information on the map is incomplete. For example, 26 of Santiago's 52 *comunas* have no population on any of their town records, and the city currently hosts 7 million residents. The LLM could have updated the population records, but I wanted the map to be representative of the GeoNames data.

# Prompting the Map

Muehlenhaus (2026) describes prompt cartography as designing web maps "through structured natural-language directives" instead of code, and argues that it "does not replace cartographic judgment; it relocates it" (p. 5). Before writing any map prompt, I wrote a short brief following the format of his Figure 1.4 (p. 12): the purpose of the map, its audience, and what readers should remember. My audience was a general reader who does not know Chile, Spanish, or Mapudungun, and Muehlenhaus is clear that "audience is not optional" (p. 14). I also set up the project with a long first prompt that gave Claude a role and its limits, which works like what he calls a system prompt, one that "establishes the LLM's worldview and boundaries" (p. 21). Then, I wrote my first map prompt using his CRAFT checklist of Context, Role, Audience, Format, and Tone (p. 24):

```
Context: I'm mapping where the names of Chile's towns come from linguistically.
The attached data has 439 places from GeoNames (towns with a population figure
plus comunas). Each one is already labelled with a language (Spanish,
Mapudungun, Quechua, Aymara, Diaguita, Mixed, Other Indigenous), a meaning
where known, and the source of the label.

Role: Act as a spatial humanities developer and web cartographer.

Audience: A general reader who doesn't know Chile, Spanish, Mapudungun or GIS.

Format: One self-contained HTML file using Leaflet, with the data embedded and
a light grey Esri basemap that needs no API key. Plot every place at its
original coordinates, coloured by language, using a colourblind-safe palette
with a letter on each marker so colour is never the only cue. Add a legend
with counts, checkboxes to show or hide each language, and a popup with the
name, language, meaning, region, population (if known) and source. Start
zoomed out to show all of mainland Chile.

Tone: Clear and careful. Say on the map that the labels are interpretations
from sources, not settled facts. Don't add or change any data.
```

Claude built four versions of a web map from this prompt and a follow-up one, including a "north to south" chart beside the map. Interestingly, Claude did not follow my prompt exactly. Muehlenhaus points out that if a map "is a hot mess for colorblind users, that's on you, not the AI" (p. 10). I asked for a colour for each language, but it grouped the languages into four colours, since seven colours cannot all be told apart by colourblind readers on a map.

In the end, I decided to make my main map in Posit Cloud, closer to the map I made in Assignment 1. The map worked, but it looked plain, and four languages shared the same green, so the whole north looked like one block.

My next prompt asked for something closer to my Assignment 1 map:

```
Act as a web cartographer. My Leaflet map of Chile's 439 town names looks plain, and four languages share one colour. Keep it as one map in the style of my Assignment 1 map, without changing any data. Give each language its own colourblind-friendly colour, colour each popup header to match its language, add a coloured dot and count for each language in the layer list, and use a relief basemap with a scale bar. Make sure Chile stays visible on small screens. Write it for a general reader, and give me the full R script for Posit Cloud.

```

This version gives each language its own colourblind-friendly colour, colours each popup header to match its language, and lists the languages with coloured dots and counts, as in my Assignment 1 map. These changes worked on visual hierarchy, colourblind safety and clear symbology.

<iframe src="{{ site.baseurl }}/assets/images/maps/chile_place_names_map.html"
width="100%"
height="650px"
style="border:none;">
</iframe>

<p style="text-align: center; font-style: italic; color: gray;">Figure 2. The language of Chile's town and comuna names, north to south.</p>

# Computational Insights

In the far north, 61% of the names come from Aymara, Quechua, or other Indigenous languages. From Ñuble to Chiloé, 52% are Mapudungun, while in Aysén and Magallanes, 75% are Spanish. Spanish names cover 47% of the places but 61% of the people, and 6 of the 10 places with the most people have Spanish names. This means Indigenous names seem to survive more in small towns than in the biggest cities.

# Reflection

Prompting might have made coding easier, but I would not have understood how to do it without the first assignment. The R notebooks we used earlier in the course without LLMs gave me a head start in making prompting easier because I can read my work. Even if the hard part of coding or learning how to code was gone, it was difficult to decide the focus of the project and review the results of the LLM. Gandhi states this too in his article: "you need to spend most of your time validating the results" (section 2.5), and I found this was even more true for the labels than for the map. Claude also brought knowledge I did not have, but its first guesses did not always match my research. For example, it labelled Coquimbo and Illapel as Quechua until the Valenzuela glossary said Mapudungun.

Looking back at my prompts, many of them had what Muehlenhaus would call vibes rather than guardrails (pp. 8–9). Short prompts like "this does not seem to work" worked, but they left many design choices to Claude. Muehlenhaus writes that "Delegation does not absolve responsibility. It relocates it" (p. 12). This notion is also supported by my own process.

For someone interested in the geographic side of the humanities, this map shows how place names keep a record of who lived in a territory and who later named it. As someone interested in the history of colonization and displacement, I see it as a map of power as much as of language. In order to make a map that’s truly accurate and does justice to the history of Indigenous peoples in the country, I would also add a dataset beyond GeoNames, such as census data on Indigenous identity by *comuna*, to compare with where Indigenous people live today.


> ### *Generative AI Statement*
>
> *I used Claude throughout this assignment.*

<p style="color: red; font-weight: bold; font-size: 1.6em;">READY FOR GRADING</p>

# Sources

[Carvajal Lazo, H. (n.d.). ¿Es el kakán la lengua de los diaguitas?](https://toponimianortechico.com/otras_publicaciones/%C2%BFEs%20el%20kak%C3%A1n%20la%20lengua%20de%20los%20diaguitas.pdf)

[El Mercurio de Antofagasta. (2022, October 23). Llaman a conmemorar el 22 de octubre como fecha de la fundación de Antofagasta.](https://www.mercurioantofagasta.cl/impresa/2022/10/23/full/cuerpo-principal/5)

[Gandhi, U. (n.d.). *Agentic coding for geospatial*. Spatial Thoughts.](https://courses.spatialthoughts.com/agentic-coding-geospatial.html)

[GeoNames. (n.d.). Data dump for Chile (CL).](https://download.geonames.org/export/dump/)

[Kitchin, R., & Lauriault, T. P. (2018). Toward critical data studies: Charting and unpacking data assemblages and their work. In J. Thatcher, J. Eckert, & A. Shears (Eds.), *Thinking big data in geography*. University of Nebraska Press.](https://www.kitchin.org/wp-content/uploads/2020/02/towards-critical-data-studies-2018.pdf)

[Memoria Chilena. (n.d.). Topónimos de origen autóctono. Biblioteca Nacional de Chile.](https://www.memoriachilena.gob.cl/602/w3-article-545957.html)

Muehlenhaus, I. (2026). *Prompt cartography: Interactive web map design with LLMs*. CRC Press. Chapter 1, "From Web Cartographer to Prompt Cartography Director," and Chapter 2, "Learning to Speak via Prompt."

Valenzuela, P. A. (1918-1919). *Glosario etimológico de nombres de hombres, animales, plantas, ríos y lugares, y de vocablos incorporados en el lenguaje vulgar, aborígenes de Chile, y de algún otro país americano* (Vols. 1-2). Imprenta Universitaria. Memoria Chilena (MC0071135, MC0071136).
