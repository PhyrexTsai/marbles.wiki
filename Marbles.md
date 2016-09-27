# Introduce Marbles

Marbles is an IBM Chaincode example about simple transaction between two parties.

## Build

- Build on IBM Bluemix by click button.  
- This button will create the project automatically, after than the project will show up on the browser.  
[![Deploy to Bluemix with PhyrexTsai version](https://bluemix.net/deploy/button.png)](https://bluemix.net/deploy?repository=https://github.com/PhyrexTsai/marbles.git)  

## Bluemix Dashboard

- Bluemix will fork this project from github than clone to its project bucket named [https://hub.jazz.net/](https://hub.jazz.net/)  
- Bluemix dashboard will show all the project your created, and you can click in to see more detail.  
- Project overview  
    - [https://hub.jazz.net/project/blockchaincode/marbles-blockchaincode-001/overview](https://hub.jazz.net/project/blockchaincode/marbles-blockchaincode-001/overview)
- Edit code
    - Bluemix provide online editor, it use github to control the code version.
    - [https://hub.jazz.net/project/blockchaincode/marbles-blockchaincode-001/code](https://hub.jazz.net/project/blockchaincode/marbles-blockchaincode-001/code)
- Build & Deploy
    - Use pipeline to handle the project deploy process.  
    - [https://hub.jazz.net/pipeline/blockchaincode/marbles-blockchaincode-001](https://hub.jazz.net/pipeline/blockchaincode/marbles-blockchaincode-001)

## About marbles project

### public
- [marbles/public](https://github.com/IBM-Blockchain/marbles/tree/master/public)

#### Part1
- [https://github.com/PhyrexTsai/marbles/blob/master/utils/ws_part1.js](https://github.com/PhyrexTsai/marbles/blob/master/utils/ws_part1.js)
- use `chaincode.<method>` to call chaincode, reference : [https://github.com/IBM-Blockchain/learn-chaincode](https://github.com/IBM-Blockchain/learn-chaincode)

#### Part2
- [https://github.com/PhyrexTsai/marbles/blob/master/utils/ws_part2.js](https://github.com/PhyrexTsai/marbles/blob/master/utils/ws_part2.js)
- use `chaincode.<method>` to call chaincode, reference : [https://github.com/IBM-Blockchain/learn-chaincode](https://github.com/IBM-Blockchain/learn-chaincode)

### routes
- Setup routes of this site.
- [marbles/routes](https://github.com/IBM-Blockchain/marbles/tree/master/routes)

### scss
- CSS file, handle the style of the website.
- [marbles/scss](https://github.com/IBM-Blockchain/marbles/tree/master/scss)

### utils
- Use websocket to create connection.
- [marbles/utils](https://github.com/IBM-Blockchain/marbles/tree/master/utils)


### views
- [marbles/views](https://github.com/IBM-Blockchain/marbles/tree/master/views) 
- Handle all the views on this website.


## Reference
[https://github.com/IBM-Blockchain/marbles](https://github.com/IBM-Blockchain/marbles)