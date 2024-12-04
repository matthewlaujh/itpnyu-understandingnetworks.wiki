Build a microcontroller-based MQTT client for an environmental sensor, and configure it to send data about its environment to a class broker for at least a week. You can use a WiFi or cellular-based controller as long as your data reaches the broker consistently. For testing purposes you should use a [public broker ](https://tigoe.github.io/mqtt-examples/#mqtt-brokers)like shiftr.io or test.mosquitto.org, but once you have the client working properly, shift your destination to the class broker (address will be given in class). You can find multiple examples at [this link](https://tigoe.github.io/mqtt-examples/).

Optional: To give yourself an extra challenge, set up a [microservice on your hosted website](https://tigoe.github.io/mqtt-examples/node-clients/) to read from the broker and save your sensor’s data to a local file on your site.

Write a summary of your work and findings on your blog. We’ll compare notes in class.

***
 
Followed the [Digital Ocean guide on setting up a MQTT Messaging Broker](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-the-mosquitto-mqtt-messaging-broker-on-ubuntu-18-04) on my server instead.

![](https://github.com/matthewlaujh/itpnyu-understandingnetworks/blob/3b17f2c0f14cf9fc59b27dc555a2ee916b88d438/documentation/mqtt.png)