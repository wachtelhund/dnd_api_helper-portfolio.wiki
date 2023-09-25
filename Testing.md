# Automated tests
Automated tests can be run with "npm test"

# Manual tests
## Test 1: Installing
### Requirements
* Internet connection
### Steps
* In an empty project, run "npm install dnd_api_helper"
* In the created package.json, add "type": "module"
* Create an index.js file
* Paste the following code in index.js: 
```js
import { EncounterCreator } from 'dnd_api_helper'

const encounterCreator = new EncounterCreator()

const monsters = await encounterCreator.getRandomMonsters(3)

console.log(monsters)
```
* run "node index.js"

### Expected result
Three random monsters will be logged in the console of any challenge rating.

## Running manual tests on the public api
### Steps
* Open the application folder locally in your terminal
* run `npm run demo`
* Open the link in the response
* Fill in the class, function and possibly paramater field
* Press execute function
### Expected
* The results format should reflect those reported [here](https://github.com/wachtelhund/dnd_api_helper/wiki/Expected-resulst-demo-application)


