
## Edge Computing Using Private LAN 

[](assets/m2m-edge.svg)
![](assets/edge-system-example.png)

<br>

Each edge endpoint device must be connected to the internet for authentication. 

### Create a project directory for each endpoint and install *m2m*.
```js
$ npm install m2m
```
## Server 1 Setup

### 1. Save the code below as server.js in your server 1 project directory.
```js
const m2m = require('m2m')

let es = new m2m.Edge({name:'edge-server1', location:'Plant-1'})
 
let serverMsg = 'node-m2m is amazing'

// Generate a random number
function genRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min
}

m2m.connect(async (result) => {
console.log(result) // success
  let port = 8125               // address port
  let host = '127.0.0.1'        // localhost
  //let host = '192.168.0.114'  // using private ip 

  es.createServer({port:port, ip:host, type:'tcp'}, (server) => { 
    // pub resource using 'random-number' topic
    server.publish('random-number', (s) => { // s = tcp socket
      let rn = genRandomInt(15, 100)
      s.send({id:s.id, topic:s.topic, value:rn, type:s.type}) 
    })

    // read resource using 'read-server-msg' topic
    server.read('read-server-msg', (s) => {
      s.send({id:s.id, topic:s.topic, message:serverMsg}) 
    })

    // write resource using 'write-server-msg' topic
    server.write('write-server-msg', (s) => {
      if(s.payload){
        serverMsg = s.payload.message
      }	
      s.send({id:s.id, topic:s.topic, message:serverMsg}) 
    })
  })
})
```
### 2. Start your application.
```js
$ node server.js
```

## Server 2 Setup

### 1. Save the code below as server.js in your server 2 project directory.
```js
const m2m = require('m2m')

let edge = new m2m.Edge({name:'edge-server2', location:'Plant-2'})

// Generate a random number
function genRandomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min
}

async function main(){
  let result = await m2m.connect()
  console.log(result) 

  let port = 8126		        
  let host = '127.0.0.1' 	       
  //let host = '192.168.0.115' 	// using private ip 

  let es = new edge.createServer({port:port, ip:host, type:'udp4'}) 

  // pub resource using 'random-number' topic
  es.publish('random-number', (s) => { // s = udp socket
    let rn = genRandomInt(15, 100)
    s.send({id:s.id, topic:s.topic, value:rn, type:s.type}) 
  })

  // http get resource using '/update-server-data/:id/new-data/:data' path
  es.get('/update-server-data/:id/new-data/:data', (req, res) => {
    res.send({id:res.id, query:req.query, params:req.params})
  })

  // http post resource using '/machine-control/:id/actuator/:number/action/:state' path
  es.post('/machine-control/:id/actuator/:number/action/:state', (req, res) => {
    if(req.body){
      res.send({id:res.id, path:res.path, query:req.query, params:req.params, body:req.body})
    }
  })
}

main()
```
### 2. Start your application.
```js
$ node server.js
```

## Client Setup

### 1. Save the code below as client.js in your client project directory.
```js
const m2m = require('m2m')

let edge = new m2m.Edge({name:'edge-client1', location:'QA-Team'})

m2m.connect()
.catch(console.log)
.then(console.log) 
.then(async () => {

  let ec1 = new edge.client({ port:8125, ip:'127.0.0.1', type:'tcp'})
  let ec2 = new edge.client({ port:8126, ip:'127.0.0.1', type:'udp4'}) 

  try{
    let r1 = await ec1.read('read-server-msg')
    console.log('ec1 result1', r1)

    let r2 = await ec1.write('write-server-msg', {message:'node-m2m is awesome'})
    console.log('ec1 result2', r2)

    let r3 = await ec1.read('read-server-msg')
    console.log('ec1 result3', r3)
   }
   catch(e){
     console.error('ec1 error:', e.message)
   }
		
  try{
    let gr = await ec2.get('/update-server-data/320/new-data/'+JSON.stringify({pet:'cat', name:'Captain'})+'?name=Rv')
    console.log('ec2 get result', gr)

    let pr = await ec2.post('/machine-control/150/actuator/5/action/on?name=Ed', {id:200, state:'true'})
    console.log('ec2 post result', pr)
  }
  catch(e){
    console.error('ec2 error:', e.message)
  }

  // subscribe using a polling interval of 15 secs 
  ec1.subscribe({topic:'random-number', pollInterval:15000}, (data) => {
    if(data.error){
      console.error('ec1 subscribe error:', data.error)
      return
    }
    console.log('ec1 subscribe random-number', data)
  })

  // subscribe using the default polling interval of 5 secs
  // using the shorthand sub instead of subscribe  
  ec2.sub('random-number', (data) => {
    if(data.error){
      console.error('ec2 sub error:', data.error)
      return
    }
    console.log('ec2 subscribe random-number', data)
  })

  setTimeout(async () => {
    /*try{
    let result = await ec1.unsub('random-number')
      console.log('ec1 unsub', result) // true if successful
    }
    catch(e){
      console.error('ec1 unsub error:', e.message)
    }*/

    // or using an asynchronous callback for the result
    ec1.unsubscribe('random-number', (result) => { 
      if(result.error){
        console.error('ec1 unsub error:', result.error)
        return
      }
      console.log('ec1 unsub random-number', result) // true if successful
    })
  }, 25000)

   setTimeout(async () => {
     try{
       let result = await ec2.unsub('random-number')
       console.log('ec2 unsub random-number', result) 
     }
     catch(e){
       console.error('ec2 unsub error:', e.message)
     }
  }, 45000)	
})
```
### 2. Start your application.
```js
$ node client.js
```

### The expected output should be similar as shown below.
```js
Connecting to m2m server: https://www.node-m2m.com

********************************************
   m2m ver: 2.5.7
   os: linux
   cpu type: x64
   endpoint: edge
   id: 9dc4ccbf (auto-generated)
   m2m server: https://www.node-m2m.com 
********************************************
success
Edge server udp4 127.0.0.1:8126 ready: true
Edge server tcp 127.0.0.1:8125 ready: true
ec1 result1 { topic: 'read-server-msg', message: 'node-m2m is amazing' }
ec1 result2 { topic: 'write-server-msg', message: 'node-m2m is awesome' }
ec1 result3 { topic: 'read-server-msg', message: 'node-m2m is awesome' }
ec2 get result {
  query: { name: 'Rv' },
  params: { id: '320', data: '{"pet":"cat","name":"Captain"}' }
}
ec2 post result {
  path: '/machine-control/150/actuator/5/action/on?name=Ed',
  query: { name: 'Ed' },
  params: { id: '150', number: '5', state: 'on' },
  body: { id: 200, state: 'true' }
}
ec2 subscribe random-number { topic: 'random-number', value: 35, type: 'udp4' }
ec1 subscribe random-number { topic: 'random-number', value: 31, type: 'tcp' }
ec2 subscribe random-number { topic: 'random-number', value: 18, type: 'udp4' }
ec2 subscribe random-number { topic: 'random-number', value: 37, type: 'udp4' }
ec1 subscribe random-number { topic: 'random-number', value: 16, type: 'tcp' }
ec2 subscribe random-number { topic: 'random-number', value: 82, type: 'udp4' }
ec2 subscribe random-number { topic: 'random-number', value: 40, type: 'udp4' }
ec1 unsub random-number true
ec2 subscribe random-number { topic: 'random-number', value: 87, type: 'udp4' }
ec2 subscribe random-number { topic: 'random-number', value: 29, type: 'udp4' }
ec2 subscribe random-number { topic: 'random-number', value: 87, type: 'udp4' }
ec2 unsub random-number true
```


