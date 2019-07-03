```
themes/
├── dist/
│   ├── assets/
│   │   │── css/
│   │   │   └── index.css
│   │   │── js/
│   │   │   └── index.js
│   │   │── images/
│   │   │   └── image.png
│   │   └── fonts/
│   │   │   └── fonts.woff
│   └── index.html
└── src/
    ├── scss/
    │   └── index.scss
    ├── node_modules/
    └── vendors/
```

Di dalam folder ```themes/```, mempunyai dua folder ```dist/``` dan folder ```src/```. Folder ```src/``` merupakan folder source yang di mana isinya terdapat thirds party component dan sass file. 

### scss/
Folder `scss/` untuk menaruh semua file sass yang nantinya akan di generate di dalam folder `dist/assets/css/`. Folder ini dibuat terpisah dengan folder `assets/css/` karena file sass tidak diperlukan untuk dapat diupload ke dalam server. Untuk tool yang dapat digunakan untuk genereta file sass ke css dapat menggunakan command line sass, atau menggunakan tool Scout-App [https://scout-app.io/](https://scout-app.io/) (Free).

### node_modules/
Folder `node_modules/` merupakan folder hasil dari generate NPM ketika kita menginstall sebuah third party menggunakan npm module, penggunaan NPM ini sangat di recommend kan ketika sebuah third party menyediakan feature ini. Seperti contoh kita akan menginstall Bootstrap Framework, kita bisa menggunakan command `“npm install bootstrap --save”` yang mana node akan menginstall bootstrap framework dan melakukan save command sekaligus di file package.json. 

### vendors/
Folder `vendors/` merupakan folder yang isinya semua file vendors yang mana mereka tidak menyediakan fungsi node untuk peng install an, tetapi hampir semua third party sekarang menyediakan fungsi node sebagai standard peng install an.