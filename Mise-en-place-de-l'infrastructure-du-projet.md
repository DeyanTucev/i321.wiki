# Mise en place de l'infrastructure

Pour cette étape on va se baser sur le fait que vous ayez déjà installé express

exécutez la commande
```npx express-generator```

### résultat de la commande : 
```
├── app.js
├── bin
│   └── www
├── package.json
├── public
│   ├── images
│   ├── javascripts
│   └── stylesheets
│       └── style.css
├── routes
│   ├── index.js
│   └── users.js
└── views
    ├── error.pug
    ├── index.pug
    └── layout.pug
```
Retirez de dossier "views" ainsi que les fichiers qu'il contient 
### résultat final:
```
├── app.js
├── bin
│   └── www
├── package.json
├── public
│   ├── images
│   ├── javascripts
│   └── stylesheets
│       └── style.css
└── routes
    ├── index.js
    └── users.js
```

retirez tout ce qui se trouve dans votre app.js et replacez le par ça : 
```
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
    res.send('Hello World!')
})

app.listen(port, () => {
    console.log(`Example app listening on port ${port}`)
})
```