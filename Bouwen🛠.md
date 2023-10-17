# Bouwen

Voor deze opdracht heb ik de taak gekregen om 1 pagina te maken waarbij je een mooie pagina hebt waarin je je opgeslagen huizen kunt zien met bijvoorebeeld filters naar keuze. 

## JS DIV
Ik heb gebruik gemaakt van javascript om een div op te vullen, als er een huis was werd het in de div toegevoegd met de naam, prijs, vierkantemeters en aantal slaapkamers.

```ruby
for (let i of products.data) {
  //Create Card
  let card = document.createElement("div");
  //Card should have category and should stay hidden initially
  card.classList.add("card", i.category, "hide");
  //image div
  let imgContainer = document.createElement("div");
  imgContainer.classList.add("image-container");
  //img tag
  let image = document.createElement("img");
  image.setAttribute("src", i.image);
  imgContainer.appendChild(image);
  card.appendChild(imgContainer);
  //container
  let container = document.createElement("div");
  container.classList.add("container");
  //product name
  let name = document.createElement("p");
  name.classList.add("product-name");
  name.innerText = i.productName.toUpperCase();
  name.style["color"] = "rgb(0, 97, 150)";
  name.style["font-weight"] = "bold";
  container.appendChild(name);
  //price
  let price = document.createElement("i");
  price.innerText = "€" + i.price;
  container.appendChild(price);
  card.appendChild(container);
  document.getElementById("products").appendChild(card);
  //m2 
  let m4 = document.createElement("p");
  m4.innerText = i.m4 + "m²";
  container.appendChild(m4);
  card.appendChild(container);
  document.getElementById("products").appendChild(card);
  //sleeprooms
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