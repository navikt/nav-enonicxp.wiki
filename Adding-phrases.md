## Logic ##
The key for the locale message has the form part.domain.key=message
The domain can be ommited.
The i18nUtil helper has the `parseBundle` method which takes the locale as parameter and returns the locale bundle as JSON
 E.g.:
```javascript
// Example from page-nav.js
var langBundles = lang.parseBundle(content.language).pagenav;
// returns
// {
//   ...
//   user: {
//    ...
//    logIn: 'Log in',
//    logOut: 'Log out',
//    ...
//    },
//    search: 'Search',
//    ...
// } 
```
## Usage ##

To register a new message:
run `node createPhrases.js` from source directory to add a new key to all bundles

To register a new language:
Create a new phrases_<new locale>.properties file.
Edit createPhrases.js with the new locale in the schema object.


