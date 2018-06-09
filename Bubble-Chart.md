On Bubble Chart the form must be filled as follows:

* You can change the name of Bubble Chart or leave the default name (BubbleChart)
* In the url (Link) you have to put:
    * The protocol (ws or wss);
    * Url to MQTT Broker
    * Listening port
    * E.g. of full url: **ws://example.com:9001**
* In "Topic" you have to put the topic you want to subscribe.
* The authentication is optional, but if you want to connect in your private brokers you have to fill you username and your password.

### Json
```json
{
    "name": "Name of chart",
    "type": "buble",
    "data": {
        "label": "nome",
        "values": {
            "x": 3,
            "y": 3,
            "r": 2
        }
    }
}
```
**Note:** The "name" field can be **""** if you want to define the name on form


E.g.:

```json
{
    "name": "",
    "type": "buble",
    "data": {
        "x": 3,
        "y": 3,
        "r": 2
    }
}
```

<p align="center">
    <img width="50%" src="https://i.imgur.com/6Y1r8AR.png" title="Bubble Chart" />
</p>