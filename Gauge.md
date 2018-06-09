On Gauge the form must be filled as follows:

* You can change the name of Gauge or leave the default name (Gauge)
* In the url (Link) you have to put:
    * The protocol (ws or wss);
    * Url to MQTT Broker
    * Listening port
    * E.g. of full url: **ws://example.com:9001**
* In "Topic" you have to put the topic you want to subscribe.
* In "Min. Value" you have to put the minimal value expected.
* In "Max.Value" you have to put the maximal value expected.
* The authentication is optional, but if you want to connect in your private brokers you have to fill you username and your password.

### Json
```json
{
    "name": "Name of chart",
    "type": "gauge",
    "max": 30,
    "min": 0,
    "data": {
      "value": 15
    }
}
```
**Note:** The "name", "max" and "min" fields can be **""** if you want to define this values on form

E.g.:

```json
{
    "name": "",
    "type": "gauge",
    "max": "",
    "min": "",
    "data": {
      "value": 15
    }
}
```

<p align="center">
    <img width="50%" src="https://i.imgur.com/4n4tC7W.png" title="Gauge Chart" />
</p>