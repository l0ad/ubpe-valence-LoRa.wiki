The following describes how to add a gateway that uses UDP forwarding

## Getting started

From TTN console, navigate through sections, up to gateways home page:

![ttn-gateway-home](uploads/1cc6ce5eb7545a6247afdb50aded4694/ttn-gateway-home.png)

Then, select `add gateway`.

## Gateway configuration

In order to configure a gateway forwarding LoRa frame to TTN using UDP, check `I'm using the legacy packet forwarder` box. Form is updated with required fields.
> Main data expected here is `Gateway EUI`.

Then, fill the form:
![ttn-gateway-udp](uploads/e8b7ba7a15be1dd1f018888f897a1ff2/ttn-gateway-udp.png)

Then, select `Register Gateway`(bottom-right corner, not visible on screenshot):

![ttn-gateway-udp-done](uploads/25b130dac105ac5dbac22128323cb367/ttn-gateway-udp-done.png)

If the gateway is already configured to forward Lora frames to TTN [as described here] (https://gitlab.iut-valence.fr/jeans/ubpe2021/-/wikis/chirpstack/gateway-os/Forwarding-LoRa-frames-using-UDP-(to-TTN,-...)), it should the appear connected in TTN console since it beacons periodically:

![ttn-gateway-udp-connected](uploads/efb482673aac8807b2d096e4abbdef56/ttn-gateway-udp-connected.png)