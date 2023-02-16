This section describes how to remotely retrieve live application data, connecting to TTN MQTT broker.

This requires to set up TTN MQTT integration, and either using a general-purpose MQTT client or writing an ad'hoc one.

## Setting up MQTT integration

From application home page, select `Integrations` (from left-sidebar) and then `MQTT`:

![TTN-MQTTIntegration-01](https://user-images.githubusercontent.com/2324876/219320405-58892e94-6cdd-430d-be5f-09cbcda212f1.jpg)

Then select `Generate API Key`  (`iut-valence-ubpe-hao@ttn`/ *API Key* will further be used as MQTT client credentials):

![TTN-MQTTIntegration-02](https://user-images.githubusercontent.com/2324876/219320413-37281890-a9d7-4468-b817-5942c6b1f863.jpg)

⚠️ Immediately copy and save the API Key since it couldn't be further retrieved!

To see all API keyx, select `API Keys` (from left-sidebar):

![TTN-MQTTIntegration-03](https://user-images.githubusercontent.com/2324876/219320424-a504544a-8bed-4110-b131-424a952da2dd.jpg)

Selcting an API key allows to give it a more friendly name, and to tune access rights (here limitedf to `read application data`):

![TTN-MQTTIntegration-04](https://user-images.githubusercontent.com/2324876/219320427-a1f0994d-43a8-4783-aa55-7d08ac55e512.jpg)

![TTN-MQTTIntegration-05](https://user-images.githubusercontent.com/2324876/219320429-2c733828-31b9-41b4-91c2-77b15eaf8408.jpg)

## Accessing data using a general purpose MQTT client

The client used here is `MQTT Explorer`, an open source MQTT client that can be found [here](http://mqtt-explorer.com).

Once launched, configure a new connection by filling fields with relevant information:

![TTN-MQTTIntegration-06](https://user-images.githubusercontent.com/2324876/219343631-b5ffa0ca-73e6-4c9b-b07c-14a07ea548dd.jpg)

⚠️ _Certificate validation_ has to be disable and _user/password_ must be filled with credentials obtained previously while configuration TTN MQTT integration.

Then, establish connection and wait for incoming messages to be retrieved:

![TTN-MQTTIntegration-07](https://user-images.githubusercontent.com/2324876/219343642-cf820f3a-63d6-4379-9c54-8be385db85c9.jpg)

⚠️ Only new MQTT messages can be retrieved, older are lost.
