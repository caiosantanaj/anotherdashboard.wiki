On BarChart the form must be filled as follows:

* You can change the name of barChart or leave the default name (BarChart)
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
    "type": "bar",
    "data": {
        "label": "name",
        "value": 2
    }
}
```
**Note:** The "name" field can be **""** if you want to define the name on form


E.g.:

```json
{
    "name": "",
    "type": "bar",
    "data": {
        "label": "name",
        "value": 2
    }
}
```

<p align="center">
    <img width="50%" src="https://i.imgur.com/gX7XZ7G.png" title="Bar Chart" />
</p>