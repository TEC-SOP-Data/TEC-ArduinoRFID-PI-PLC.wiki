Evt en blok code til opsætning af pi'en

```
import express from 'express'
import snap7 from 'node-snap7'

// Create a new instance of the snap7 client
const client = new snap7.S7Client()

// Create an instance of the express app
const app = express()
// Specify the port number for the app to listen on
const port = 3000

// Define a dictionary that maps vehicle IDs to tag numbers in the PLC
const vehicleTag: { [key: string]: number } = {
    "e067eb19":  9
}

// Define an endpoint that accepts two parameters: station and vehicleId
app.get('/:station/:vehicleId', (req, res) => {

    // Attempt to connect to the PLC using the ConnectTo method of the S7Client object
    client.ConnectTo('192.168.0.1', 0, 1,(err)=>{
        // If there is an error connecting to the PLC or the client is not connected, log an error message and return
        if (!client.Connected() || err){
            console.error('Tag scanned while not connected to plc', err)
            return
        }
        // Log the parameters passed to the endpoint
        console.log(req.params)

        // Create a buffer with two bytes and write the tag number associated with the vehicle ID to the buffer
        const buffer = Buffer.alloc(2)
        buffer.writeUint16BE(vehicleTag[req.params.vehicleId] || 0)
        console.log(buffer)
        
        // Parse the station parameter as an integer
        const station = parseInt(req.params.station)

        // If the station parameter is less than or equal to 0, return without writing to the PLC
        if (station <= 0) { return }
        
        // Write the buffer to a specific memory address in the PLC using the DBWrite method of the S7Client object
        client.DBWrite(1, (station - 1) * 2, 2, buffer)

        // Disconnect from the PLC
        client.Disconnect()
    })
})

// Start the app listening on the specified port
app.listen(port, () => {
    console.log('Example app on port:' + port)
})
```typescript

gamgwa
