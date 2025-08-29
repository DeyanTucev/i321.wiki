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
Modifiez l'arborescence pour que ça ressemble au schéma ci-dessous
### résultat final:
```
├── app.js
├── .env
├── package.json
├── server.js
├── controllers
│   ├── ingredientController
│   └── pizzaController
├── package.json
├── middleware
│   └── errorHandler.js
└── routes
    ├── index.js
    └── pizzas.js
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