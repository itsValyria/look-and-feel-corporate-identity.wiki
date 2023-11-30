# 📅 21-11-2023 | 5 code conventies

In deze opdracht heb ik 5 zelf gekozen code conventies van de [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html#:~:text=Do%20not%20use%20entity%20references,as%20well%20as%20among%20teams) gevolgd. Ik ga ze hier kort uitleggen.

### 1. Two space indents
Deze is relatief simpel, namelijk, gebruik 2 spaces per keer. Gebruik geen tabs en mix geen tabs en spaces voor indents.

**Jeeeej!**
```html
<header>
  <p>Goed zo!</p>
</header>
```

**Boooo!**
```html
<header>
      <p>Goed zo!</p>
</header>
```

### 2. Remove trailing white spaces
Deze is ook niet heel moeilijk, dit betekent namelijk dat je geen spatie neer moet zetten waar hij niet hoort! 

**Jeeeej!**
```html
<p>What?!</p>
```

**Boooo!**
```html
<p>What?! </p>
```

### 3. Validate HTML
Gebruik zo veel mogelijk valide HTML! Je kunt tools gebruiken zoals de [W3C HTML Validator](https://validator.w3.org/nu/) om het te testen.

**Jeeeej!** <br>
![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/ac07c25e-34c6-4a0d-b147-5e0f93610be4)

**Boooo!** <br>
![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/2a47e004-a126-4a59-800b-9d31f33af8bf)

### 4. Class naming
Gebruik generieke of specifieke class names. 

**Jeeeej!**
```css
.gallery {}
.login {}
.aux {}
.alt {}
```

**Boooo!**
```css
.yeeey {}
.doei {}
.ikverzinmaarwat {}
.idk {}
```

### 5. Class Name Style
Gebruik class names die kort zijn, maar zo lang als nodig om ze goed te kunnen begrijpen. Dit verbetert de code efficiency!

**Jeeeej!**
```css
.nav {}
.author {}
```

**Boooo!**
```css
.navigation {}
.atr {}
```


# 📅 21-11-2023 | Navigation

Vandaag ben ik begonnen met de website, en heb ik geprobeerd een hamburger menu te maken. Het kostte wat tijd en moeite, maar na het uit proberen van een aantal verschillende manieren is het me uiteindelijk gelukt. Dit is hoe de uitgeklapte navigation bar er op dit moment uit ziet!

![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/62475ce8-0ba2-4017-b28b-6f9c0551ed34)

Door op het hamburger menu te klikken, word er een extra class toegevoegd aan de navigatie bar waardoor deze visible wordt.

```js
window.addEventListener('load', () => {
    const ham = document.querySelector('.header__icon');
    const nav = document.querySelector('.header__nav');

    ham.addEventListener('click', () => {
        nav.classList.toggle('header__nav--visible');
    });
});
```
```css
.header__nav--visible {
  max-height: 20vh;
}
```


# 📅 22-11-2023 | Mobile First

Vandaag heb ik de mobiele versie van de site af gemaakt. Ik ben voor een wat andere look gegaan dan de vorige keer, namelijk door geen groene achtergrond te gebruiken, maar meer voor een ''article'' look te gaan door het wit te houden. Dit zorgt ervoor dat de informatie makkelijk leesbaar voor de lezer.

![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/788fbea7-788f-4736-93b8-bb05a5ab7b45)
![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/56c26019-b077-42ac-b494-9868ed22f218)

# 📅 27-11-2023 | Responsive

Jeeej, de site is eindelijk responsive. Dit betekent dat hij op zowel mobiel, tabet, laptop en desktop goed te bekijken en te lezen is. Hieronder een mooie visual van hoe dat er dan uit ziet:

![Sprint_4_-_POS](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/35919402-0252-436e-aa18-e6014be4281a)

Hieronder kun je zien welke **Media Queries** ik heb gebruikt om deze site responsive te maken. <br>
Ik heb vooral dingen als ```font-size``` aangepast, verder waren er eigenlijk niet heel veel veranderingen bij elke Media Query.

```css
/* Size M Device - Tablet */

@media (min-width: 768px) and (max-width: 1023px) {}

/* Size L-XL Device - Laptop-Desktop */

@media (min-width: 1024px) {}
```