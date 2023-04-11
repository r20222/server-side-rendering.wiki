Het was mijn doel om te leren hoe ik ipv 10 verschillende product pagina's te hebben, maar 1 productpagina hoefde te hebben waar de juiste producten in gaan worden weergegeven op een dynamische manier.
 
Na mijn Countries project snapte ik het idee goed en wilde ik mijn nieuwe opgedane kennis testen door het bij deze opdracht, 'server-side-rendering', ook te maken.
Ik ga hier proberen het stap voor stap uit te leggen:

## Stap 1

Maak in ejs een producten pagina aan. Bijvoorbeeld genaamd `producten.ejs`.

## Stap 2

Voeg in de `producten.ejs` de `head.ejs` en de `foot.ejs` toe met `<%- include('./partials/head.ejs') %>` en `<%- include('./partials/foot.ejs') %>`.

## Stap 3

Ga naar de index.ejs pagina. Zorg dat je hier op een juiste manier goed linkt naar `producten.ejs`.
Je wilt bijvoorbeeld bepaalde producten gaan laden in `producten.ejs`. Om dit te doen moet je in de slug/query bepaalde informatie meegeven over welke producten je precies wilt dat geladen gaan worden.

Bekijk de onderstaande code:

```EJS
<% categories.forEach(category => { %>
   <a href="/producten?categorieId=<%= category.id %>"><%= category.titel %>/a>
<% }); %>
```

In dit voorbeeld zie je een link van `<%= category.titel %>` die verwijst naar naar `producten.ejs` met `/producten` en daarna een `?` die aangeeft dat de query begint. We geven hier aan de we een categorieId meegeven. Omdat je in de index meerdere categoriën kan aandrukken halen we de categoryId van de desbetreffende `<%= category.titel %>` op met `<%= category.id %>`. 

## Stap 4

Ga naar de server.js om een route aan te maken naar de `producten.ejs` pagina. 

Bekijk deze onderstaande code:

```EJS
app.get('/productpagina', async (request, response) => {
  const query = request.query.categorieId
  const productenUrl = url + `/producten?categorieId=${query}`

  await fetchJson(productenUrl).then((data) => {
    response.render('producten', {data: data} )
  })
})
```
Met `const query = request.query.categorieId` maak je een variabel van de categorieId die je had meegeven bij stap 3. En met `const productenUrl = url + `/producten?categorieId=${query}` maak je een variabel van de URL die de speciefieke producten informatie bevat van je opgevraagde producten. Met de fetchJson stuur je die informatie door naar de `producten.ejs` pagina.

## Stap 5

Ga nu naar de `producten.ejs` pagina, en geef daar aan welke informatie je zou willen weergeven van de aangeklikte categorie. 

