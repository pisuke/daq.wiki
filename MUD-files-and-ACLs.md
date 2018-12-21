DAQ uses [MUD files](https://datatracker.ietf.org/doc/draft-ietf-opsawg-mud/) to enforce network policies at port level.

The following tutorial explains where MUD files are located and how to generate network access control lists that are compatible with Faucet.

## Location of MUD files

MUD files are located inside the `mud_files` directory. To show the content of this folder, type the following command in the terminal:

```
ls mud_files/
```

This will show the available MUD files and it will look similar to this:

```
bacnet_frdev.json  bacnet.json	bacnet_todev.json  controller.json  default.json  lightbulb.json  telnet.json
```

Several MUD files are provided for initial testing. If assigned to devices, they restrict the capability of the device to communicate on a specific port and direction. For instance.

* The `default.json` MUD file is a minimalistic example that does not allow the device to communicate at all.
```
{
  "ietf-mud:mud": {
    "mud-version": 1,
    "last-update": "2018-03-02T11:20:51+01:00",
    "cache-validity": 48,
    "is-supported": true
  }
}
```

Go to the next tutorial > [[Device specifications and groups]]