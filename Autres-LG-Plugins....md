# Homebridge:

Installer un container HomeBridge de base ( default port 8581 )

```docker run --net=host --name=homebridge -v $(pwd)/homebridge:/homebridge oznu/homebridge:ubuntu```

Via l'interface, rechercher le plugin `wideq` l'installer le tester...

# Home Assistant:

Installer un container Home Assistant ( default port 8123 ) puis installer le plugin suivant: https://github.com/ollo69/ha-smartthinq-sensors.

En vrai, il faut d'abords installer le plugin, i.e. copier les fichiers dans le répertoire host /custom_components qui est partagé avec le container.
```
docker run -d --name homeassistant --privileged \
 -e TZ=MY_TIME_ZONE -v /hass:/config --network=host --volume /custom_components:/config/custom_components \
 ghcr.io/home-assistant/home-assistant:stable
```

## Domoticz

```
docker run -d -p 8080:8080 -p 8443:443 -v /userdata:/opt/domoticz/userdata -e TZ=Europe/Paris --name=domoticz domoticz/domoticz
```
(Il n'y a pas besoin d'ajouter des devices USB, sinon il faudrait les ajouter en les identifiant via `lsusb` avec l'argument: `--device=<device_id>` see https://hub.docker.com/r/domoticz/domoticz)

Installer le plugin LGThinq https://github.com/majki09/domoticz_lg_thinq_plugin Puis tester suivant sa doc...
