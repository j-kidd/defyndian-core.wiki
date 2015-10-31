#Defyndian 



The Defyndian Core contains three main components, DefyndianNode, DefyndianActor and DefyndianSensor; the base class DefyndianNode represents an object within a Defyndian network, with the Actor and Sensor being types of Node.

A Node handles functionality common to all components, configuration, logging and making and maintaining connections to both the message broker and database. Messages are passed between Nodes by placing them in an outbox, and retrieving them from an inbox; the Node will handle sending/receiving from the network asynchronously.

A Sensor is a type of node, it puts messages into the system in response to some 'sensor'; the two methods to implement a Sensor are sensorFired, which returns a collection of a generic type (ie. events of some kind, names of new network devices, temperatures, times etc. ) and createMessages which processes this collection and usually puts messages in the outbox for sending. See [Test Sensor](https:/www.github.com/j-kidd/defyndian-test-sensor)

An Actor is a type of node, it receives messages it registers for and then acts upon them. For each message it receives the actor calls handleMessage which implements the Actor specific logic. See [Test Actor](https:/www.github.com/j-kidd/defyndian-test-actor)  
