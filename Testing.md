## Test 1: Installing
### Requirements
* Internet connection
### Steps
* In an empty project, run "npm install dnd_api_helper"
* Create an index.js file
* Paste the following code in index.js: 
```js
import { EncounterCreator } from 'dnd_api_helper'

const encounterCreator = new EncounterCreator()

const monsters = await encounterCreator.getRandomMonsters(3)

console.log(monsters)
```
* run "node index.js"

### Excpected result
Three random monsters will be logged in the console of any challenge rating.

