# Bouwen

Voor deze opdracht heb ik de taak gekregen om 1 pagina te maken waarbij je een mooie pagina hebt waarin je je opgeslagen huizen kunt zien met bijvoorebeeld filters naar keuze. 

## Products
Ik heb grid gebruikt om het responsive te maken. Als er sprake is van een kleinere beeld zullen er maar bijvoorbeeld 2 huizen naast elkaar te zien zijn, maar bij een normale scherm van 1920 pixels breed zullen er 4 huizen naast elkaar te zien zijn.

```html
              <div id="products"></div>
```

```css
  #products {
    display: grid;
    grid-template-columns: auto auto auto auto;
    grid-column-gap: 1em;
    margin-left: 1em;
    margin-right: 1em;
  }
```

## JS DIV
Ik heb gebruik gemaakt van javascript om een div op te vullen, als er een huis was werd het in de div toegevoegd met de naam, prijs, vierkantemeters en aantal slaapkamers.

```js
for (let i of products.data) {

  let card = document.createElement("div");
  //Card should have category and should stay hidden initially
  card.classList.add("card", i.category, "hide");

  let imgContainer = document.createElement("div");
  imgContainer.classList.add("image-container");

  let image = document.createElement("img");
  image.setAttribute("src", i.image);
  imgContainer.appendChild(image);
  card.appendChild(imgContainer);

  let container = document.createElement("div");
  container.classList.add("container");

  let name = document.createElement("p");
  name.classList.add("product-name");
  name.innerText = i.productName.toUpperCase();
  name.style["color"] = "rgb(0, 97, 150)";
  name.style["font-weight"] = "bold";
  container.appendChild(name);

  let price = document.createElement("i");
  price.innerText = "€" + i.price;
  container.appendChild(price);
  card.appendChild(container);
  document.getElementById("products").appendChild(card);

  let m4 = document.createElement("p");
  m4.innerText = i.m4 + "m²";
  container.appendChild(m4);
  card.appendChild(container);
  document.getElementById("products").appendChild(card);

  let slaapkamers = document.createElement("p");
  slaapkamers.innerText = i.slaapkamers + " slaapkamers";
  container.appendChild(slaapkamers);
  card.appendChild(container);
  document.getElementById("products").appendChild(card);
```

## Code conventies
Hieronder staan de afgesproken code conventies

* Alle classes in engels
* 1 wit regel
* Spatie na propertie naam in CSS
* Kebab case gebruiken -- [Referentie Kebab case](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/HTML#class_and_id_names)
* Fonts word gemaakt met px


Bewijs van Code conventies:

```
.nav__links a,
  .cta,
  .overlay__content a {
    font-family: "Montserrat", sans-serif;
    font-weight: 500;
    color: #edf0f1;
    text-decoration: none;
    background-color: #fbb024;
    padding: 10px;
    border-radius: 5px;

  }
  
  .nav__links {
    list-style: none;
    display: flex;
  }
  
  .nav__links li {
    padding: 0px 20px;
  }
  
  .nav__links li a {
    transition: color 0.3s ease 0s;
  }
  
  .nav__links li a:hover {
    color: grey;
  } 
```

Eerste vier code conventies worden hier laten zien, door middel van 1 witregel, alle classes in het engels, spatie na propertie in CSS en gebruik van kebab case.