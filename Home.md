# Bienvenue sur le Wiki du BOT Discord "Zizou"

# Je n'ai plus du tout le temps et l'envie de travailler sur le bot même si ce fut un grand plaisir de passer des après-midis à coder dessus et implemanter de nouvelles commandes, inutiles certes, mais sympa 😉

###  We are looking for translator ! -> https://github.com/sivelswhy/Zizou/wiki#but-how-can-i-help-for-translation-

Ce Wiki est à but informatif et n'est pas indispensable à l'utilisation du BOT.
Veuillez noter que le bot est encore en développement et que les screens fourni sur la documentation ne sont pas forcément à jour.

## Ressources Utiles 
* **[✉️ Inviter le BOT](https://discord.com/api/oauth2/authorize?client_id=964222935445426246&permissions=139707534529&scope=bot%20applications.commands)**

* **[⚒️ Contribuer au développement/voir le code source](https://github.com/sivelswhy/Zizou)**

* **[🕰️ Statut Du bot](https://zizoustatus.statuspage.io/)**

***

### Librairies Utilisés 

| Utilisation de la librairies  | Nom de la libraire |
| ------------- | ------------- |
| 🔗 Lien avec l'api de Discord  | [Discord.JS](https://discord.js.org/)  |
| 🌤️ Météo  | [News API](https://newsapi.org/) |
| 🤳 Qrcode  | [GoQR](https://goqr.me/) |
| 🦠 Virus  | [Virus Total API](https://www.virustotal.com) |
| 👨‍🦲 Visage Inexistant  | [This Person Does Not Exist](https://this-person-does-not-exist.com/en) |
| 🚌 Bus de normandie | [API NomadCar14](https://nomadcar14.fr) |
| 🖼️🧳 Stockage d'images en ligne | [Cloudinary](https://cloudinary.com) |

# Translation

At the moment, translation only works with commands name (
![image](https://user-images.githubusercontent.com/82051273/193452245-9173387e-55f6-4451-b7ce-ca344195ac29.png)
), even if we are working on making it work with commands responses.

* Q : How can I set the languages of the commands for my server ?
* A : The language used is the one in your **[discord account settings](https://support.discord.com/hc/en-us/articles/216406447-How-can-I-change-Discord-s-Language-)**.

### But how can I help for translation ?

You can help translations with going to the [`localization file`](https://github.com/sivelswhy/Zizou/tree/master/localization), create a file named with `yourLanguageCode.json`, for example `pl.json` for Polish and copying the content of the file [`fr.json`](https://github.com/sivelswhy/Zizou/blob/master/localization/fr.json) with replacing the values. Once the file done and approved by a maintainer, a maintainer will add the language to [`deployg.json`](https://github.com/sivelswhy/Zizou/blob/master/src/deployg.js) _**(If not done by yourself)**_. If needed, you can check in [`deployg.json`](https://github.com/sivelswhy/Zizou/blob/master/src/deployg.js) what a value mean.

* Q : But why isn't there a file for English translations ?

* A :  Because English is the default language of the BOT, and we directly put it in the [`deployg.json`](https://github.com/sivelswhy/Zizou/blob/master/src/deployg.js) file. If some people one day need it in a localization file, we will work on it. For Discord, if a language isn't provided in the translations, it will use the default one, so English. This is why we put English and not French, to reach more people.

Here's the list of available languages [(languages supported by discord)](https://discord.com/developers/docs/reference#locales)

|Locale|Language Name|Native Name| Country Name|
|--- | --- | --- | --- |
|da|Danish|Dansk| Denmark |
|de|German|Deutsch| Germany |
|en-GB|English, UK|English, UK| United Kingdom| 
|en-US|English, US|English, US| United States|
|es-ES|Spanish|Español| Spain |
|fr|French|Français| France | 
|hr|Croatian|Hrvatski| Croatia|
|it|Italian|Italiano| Italia |
|lt|Lithuanian|Lietuviškai| Lithuania|
|hu|Hungarian|Magyar| Hungary |
|nl|Dutch|Nederlands| Netherlands |
|no|Norwegian|Norsk| Norway | 
|pl|Polish|Polski|Poland|
|pt-BR|Portuguese, Brazilian|Português do Brasil|Brazil|
|ro|Romanian, Romania|Română|Romania|
|fi|Finnish|Suomi|Finland|
|sv-SE|Swedish|Svenska|Sweden|
|vi|Vietnamese|Tiếng Việt|Vietnam|
|tr|Turkish|Türkçe|Turkey|
|cs|Czech|Čeština|Czech Republic|
|el|Greek|Ελληνικά|Greece|
|bg|Bulgarian|български|Bulgaria|
|ru|Russian|Pусский|Russia|
|uk|Ukrainian|Українська|Ukraine|
|hi|Hindi|हिन्दी|India|
|th|Thai|ไทย|Thailand|
|zh-CN|Chinese, China|中文|China|
|ja|Japanese|日本語|Japan|
|zh-TW|Chinese, Taiwan|繁體中文|Taiwan|
|ko|Korean|한국어|South Korea|







