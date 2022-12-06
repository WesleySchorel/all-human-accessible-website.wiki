# Bouwen
## Doel:
Op mijn website is er sprake van content die niet zichtbaar is. Tijdens de bouwfase ga hier mee aan de slag.

## Bouwen:
Om informatie op mijn website te laten zien gebruik ik accordeons
```html
      <button class="accordion">Tekstalternatieven</button>
      <div class="panel">
        <p>
          <br>
        <h3>Richtlijn: 1.1</h3>
        Lever tekstalternatieven voor alle niet-tekstuele content, zodat die veranderd kan worden in andere vormen die
        mensen nodig hebben, zoals grote letters, braille, spraak, symbolen of eenvoudigere taal.
        <br><br>
        </p>
      </div>
```

Een issue in mijn repositorie voor deze website wordt aangeraden een ander HTML element te gebruiken hiervoor. 
Tijdens de bouwfase ga ik mijn code dus aanpassen zodat deze pagina toegankelijker wordt.

```html
<details>
    <summary>Richtlijn: 1.1</summary>
    Lever tekstalternatieven voor alle niet-tekstuele content, zodat die veranderd kan worden in andere vormen die
    mensen nodig hebben, zoals grote letters, braille, spraak, symbolen of eenvoudigere taal.
</details>
```

Voor de feedback knop heb ik een klein stukje JavaScript gebruikt: 
Bij een interactie veranderd de JavaScript de tekst.
```js
function myFeedback() {
  var x = document.getElementById("feedback-button");
  if (x.innerHTML === "Bedankt voor uw feedback.") {
      x.innerHTML = "Vond u deze pagina nuttig?";
  } else {
      x.innerHTML = "Bedankt voor uw feedback.";
  }
}
```