Tujuan dalam penulisan naming ini adalah, agar ada kesamaan dalam setiap penulisan code baik itu untuk single developer atau pun team. Dan reusable component / element dapat diterapkan, sehingga dapat mempersingkat dalam membangun suatu website. Dalam penulisan naming html selalu diikuti dengan ID dan Class dalam setiap section, contohnya section Header, penulisan code nya `<header id=”header” class=”header></header>` . Penulisan ID dan class yang sama ini akan memudahkan dalam hal penulisan atau rujukan ke dalam JS. 

## Common block / element  
### General  
```<div class="top">...</div>```\
```<div class="right">...</div>```\
```<div class="bottom">...</div>```\
```<div class="left">...</div>```

```<div class="heading">...</div>```\
```<div class="main">...</div>```

Secara default block turunan hanya ada dua yaitu class ```heading``` dan class ```main```.
General block / element merupakan class yang bisa di gunakan di setiap block yang dibuat. Contohnya ```<footer id=”footer” class=”footer”></footer>```

```
<footer id="footer" class="footer">
  <div class="footer__top top">...</div>
  <div class="footer__bottom bottom">...</div>
</footer>
```

Code diatas section block footer menggunakan block element di dalamnya ```<div class=”footer__top top”></div>``` class ```footer__top``` merupakan turunan element dari class ```footer``` dan class ```top``` merupakan element common, class ```top``` mengatur position default nya dan class ```footer__top``` mengatur turunan block element dari class ```footer```.
Sama hal nya dalam penggunaan common class `heading` dan class `main`. Contohnya :

```
<section id="about" class="about">
   <div class="heading">
       <h1>About</h1>
       <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit.</p>
   </div>
   <div class="main">
       <div class="card">...</div>
   </div>
</section>
```
Dalam code diatas penggunaan class `heading` sebagai header di setiap block, dan dapat diterapkan ke dalam semua block yang akan di buat. Class `heading` ini dapat mengatur fungsi _fonts, margin dan padding_ di dalamnya secara default.
Sedangkan class `main` berfungsi sebagai common element untuk main block dalam setiap block, yang isinya merupakan inti dari apa yang akan disampaikan di dalam block. 

### Element

```
<section id="block" class="block">
   <div class="heading">
       <div class="block__element">...</div>
   </div>
   <div class="main">
       <div class="block__element">...</div>
   </div>
</section>
```

Element merupakan bagian dari block dan tidak dapat berdiri sendiri, dan dalam penulisan code, element berdiri sendiri tidak di dalam block, hal ini terapkan agar penggunaan elemen dapat digunakan sebagai reusable component. Contoh penulisan code dalam sass language :
Code dibawah ini merupakan contoh penulisan code sass yang benar, block element berdiri sendiri.

`.block__element { color: aqua; }`

Code dibawah ini merupakan contoh penulisan code sass yang salah, block element di dalam block. Ini tidak dapat digunakan sebagai reusable component.

```
.block {
 .block__element {
   color: #000;
}
```

### Modifier

```
<section id="block" class="block block--mod">
   <div class="heading">...</div>
   <div class="main">
       <div class="block__element block__element--mod">...</div>
   </div>
</section>
```

Element modifier merupakan part tambahan yang digunakan ketika kita memerlukan untuk melakukan fungsi modifier dalam sebuah component. Element modifier ini hanya dilakukan satu kali dalam setiap block, dan bukan merupakan component reusable. 
Berikut ini merupakan contoh code element modifier dalam sass language. Berbeda dengan penulisan block element yang diharuskan berdiri sendiri, tetapi dalam hal penulisan code modifier diharuskan melalui turunan block itu sendiri.

```
.block {
 &.block--mod {
   .block__element {
     color: aquamarine;
}
```

## Header

Dalam block/section header mempunyai dua block yaitu block navbar `<nav id=”navbar” class=”navbar”></nav>` dan block hero `<div id=”hero” class=”hero”></div>`. Dan setiap block selalu mempunyai naming penulisan ID dan class yang sama. 

```
<header id="header" class="header">
   <!--navbar-->
   <nav id="navbar" class="navbar"> … </nav>
   <!--hero-->
   <div id="hero" class="hero"> … </div>
</header>
```

Di dalam setiap block mempunyai beberapa elemen yang bisa di sematkan, contohnya class `top, right, bottom, left`. 

```
<div id="hero" class="hero">
   <div class="left"> ... </div>
   <div class="right"> ... </div>
</div>
```

Nah, seperti contoh code di bawah, block hero mempunyai element left dan right, yang mana kedua block element tersebut bisa di sisipkan beberapa element, 

```
<div id="hero" class="hero">
   <div class="left">
       <h1>Title</h1>
       <p>Subtitle</p>
   </div>
   <div class="right">
       <img src="illustration.png">
   </div>
</div>
```

## About

```
<section id="about" class="about">
   <div class="heading">...</div>
   <div class="main">...</div>
</section>
```

Secara default penulisan block about seperti contoh di atas. About hanya mempunyai 2 turunan class `heading` dan class `main`.

## Team

```
<section id="team" class="team">
   <div class="heading top">...</div>
   <div class="main bottom">
       <div class="team__list">...</div>
   </div>
</section>
```

Secara default penulisan block team seperti contoh di atas. Team hanya mempunyai 2 turunan class `heading` dan class `main`. Dan dalam setiap turunan class dapat kita masukan turunan block element, contohnya `<div class”main”><div class=”team__list”>...</div></div>` dalam class main terdapat class `team__list` yang mana merupakan turunan dari block class `team`. 

## Contact Us

```
<section id="contact" class="contact">
   <div class="heading top">...</div>
   <div class="main bottom">
       <form>...</form>
   </div>
</section>
```

Secara default penulisan block contact seperti contoh di atas, contact hanya mempunyai 2 turunan class `heading` dan class `main`. Dan dapat di semat kan element position _top, right, bottom, left_. Untuk position class dapat di terap kan di berbagai posisi, dapat mengunakan class `right` and class `left` ataupun sebaliknya. 

## Footer

```
<footer id="footer" class="footer">
   <div class="footer__top top">...</div>
   <div class="footer__bottom bottom">...</div>
</footer>
```

Section footer menggunakan tag html footer dan mempunyai 1-2 turunan secara default, dan jika mempunyai 2 turunan maka bisa menggunakan element position. 