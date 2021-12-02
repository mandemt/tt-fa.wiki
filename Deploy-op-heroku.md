Als je je server zelf wilt deployen op het internet, zoals bij https://mandemt-application.herokuapp.com/, dan kun je dat doen met behulp van heroku.
Het is vrij eenvoudig maar eerst dien je een account aan te hebben gemaakt. 

Daarna installer je heroku met: `brew install heroku` of download het voor windows via https://devcenter.heroku.com/articles/heroku-cli
Maak dan een server op deze site met een naam naar keuze en kies waar je de server wilt. Europe is aangeraden voor een betere connectie voor jou (als je je in Nederland bevindt.) 

<img src="https://github.com/mandemt/tt-fa/blob/main/images/create-server.png" width="50%"> </img>

Daarna zorg je dat je in de CLI bent ingelogd op heroku met `heroku login`
Zorg dat je in je repository zit met de CLI en voeg de bestanden toe aan de remote repository 

`$ heroku git:remote -a servername`

`git add .`

`git commit -m "bericht"`

`git push heroku main` Dit zorgt ervoor dat je server deployed wordt. Daarna kun je de server openen op `servername`.herokuapp.com
