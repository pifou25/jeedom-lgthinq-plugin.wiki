Vérifier cet autre fork Github de Wideq, [branche api2_rebased](https://github.com/pneumaticdeath/wideq)

Peut-être aussi un projet [Proxy Thinq2Mqtt](https://github.com/mgwoj/Thinq-MQTT-Proxy) [Ce projet](https://github.com/dkneisz/Thinq-MQTT-Proxy) va dans le [docker hub](https://hub.docker.com/r/dkneisz/thinq2mqtt)

 * [thinq2_mqtt](https://github.com/Flip76/thinq2_mqtt) : Ce script python utilise [Thinq2](https://github.com/tinkerborg/thinq2-python) ou peut être [wideq - api2_merged](https://github.com/pneumaticdeath/wideq/tree/api2_merged)

... Aussi un [portage JS](https://github.com/ssut/wideq-js)

# Homebridge:

Installer un container HomeBridge de base ( default port 8581 )

```docker run -d --net=host --name=homebridge -v $(pwd)/homebridge:/homebridge oznu/homebridge:ubuntu```

Via l'interface, rechercher le plugin `wideq` l'installer le tester... Ne prend en compte que les appareils LG v1 ?? 

# Home Assistant:

Installer un container Home Assistant ( default port 8123 ) puis installer le plugin suivant: https://github.com/ollo69/ha-smartthinq-sensors.

En vrai, il faut d'abords installer le plugin, i.e. copier les fichiers dans le répertoire host /custom_components qui est partagé avec le container. Ce n'est pas clair si ce plugin est compatible v1 ou v2
```
docker run -d --name homeassistant --privileged \
 -e TZ=Europe/Paris -v /hass:/config --network=host --volume /custom_components:/config/custom_components \
 ghcr.io/home-assistant/home-assistant:stable
```

Il serait possible d'utiliser la lib sans HA avec un simple example.py:
https://github.com/ollo69/ha-smartthinq-sensors/issues/388 

# Domoticz

Le plugin LG Domoticz ne détecte que les appareils LG.v2, pas les plus anciens.

```
docker run -d -p 8080:8080 -p 8443:443 -v $PWD/domoticz:/opt/domoticz/userdata -e TZ=Europe/Paris --name=domoticz domoticz/domoticz
```
(Il n'y a pas besoin d'ajouter des devices USB, sinon il faudrait les ajouter en les identifiant via `lsusb` avec l'argument: `--device=<device_id>` see https://hub.docker.com/r/domoticz/domoticz)

Installer le plugin LGThinq https://github.com/majki09/domoticz_lg_thinq_plugin :

```
git clone https://github.com/majki09/domoticz_lg_thinq_plugin.git lgthinq
cd lgthinq
chmod +x plugin.py
docker exec -ti domoticz bash
python3 /opt/domoticz/userdata/plugins/lgthinq/example.py -c FR -l fr-FR -v
```

(à tester aussi: https://github.com/olinek2/LGAC_SmartT)

# HopenHab

Suivre [ce fil de la Community OpenHab](https://community.openhab.org/t/lg-smart-thinq/38818)

# Hubitat

Autre [fil à surveiller de la Community Hubitat](https://community.hubitat.com/t/my-god-anyone-attempted-an-lg-thinq-integration/51925)