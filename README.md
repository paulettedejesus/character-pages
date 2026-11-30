# character-pages

## API
https://rickandmortyapi.com/api/character?page=

## How paging works
What does ?page= in the URL do?
the ?page tells the rick and morty api what page i want to see view go to 

What does your page variable do when someone clicks Next?
It opens to the next page of 20 characters. 

How does your code know there are 42 pages, and how do your buttons stop at the ends?
it divides the total number of characters by 20 and uses math.ceil() to round to the next whole number. the buttons stop at the end 
nextButton.disabled = page === 42;
prevButton.disabled = page === 1; this tells the javascript where to end 
## Live site
https://paulettedejesus.github.io/character-pages/