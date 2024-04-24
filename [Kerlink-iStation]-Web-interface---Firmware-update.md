The following describes how to access Kerlink iStation Web interface and how to upgrade firmware.

# Useful resources

- [Kerlink wiki](https://wikikerlink.fr)

# Preamble

The gateway used is a **Wirnet iStation 868**, connected to a LAN/WAN using a [48V/30W PoE Adapter](http://www.cudytech.com/productinfo/1442042.html) (gateway requires less than 9W).


Gateway EUI is `7076FF00560503F6`, so short id (refering to CPU, ...) is `0503F6`.

# Accessing Web interface


This step requires a web browser on a **machine connected to the same LAN**.

The gateway web interface is accessible through either:
- `http://gw_ip` (e.g. `http://192.68.1.199`)
- `http://gw_model-gwid` (e.g. `http://klk-wiis-0503F6`), as explained in the [quick start guide](https://wikikerlink.fr/wirnet-productline/lib/exe/fetch.php?media=documentation:e-dmk-quick-start-guide-wirnet_istation_v11.0.pdf)

![image](https://github.com/l0ad/ubpe-valence-LoRa/assets/2324876/5a2ecabe-2aa8-45ef-8ec2-aee3064750ae)

Authentication (default login/pwd is `admin` / `pwd4admin`) leads to the _Overview_ page allowing to check network connection status, gateway ID and FW version:

<img width="1040" alt="image" src="https://github.com/l0ad/ubpe-valence-LoRa/assets/2324876/e9d5f866-c1a4-4184-a09f-4ecc8d512f61">

The _Administration_ page allows to:

- configure network (GSM requires a SIM and enables remote management using SMS, see [commands](https://wikikerlink.fr/wirnet-productline/lib/exe/fetch.php?media=documentation:e-con-keros_sms_commands-v1.1.pdf))

<img width="1409" alt="image" src="https://github.com/l0ad/ubpe-valence-LoRa/assets/2324876/13ac5ae5-3850-4327-bb27-9dd4b53a229e">

- upgrade firmware:

<img width="1409" alt="image" src="https://github.com/l0ad/ubpe-valence-LoRa/assets/2324876/8a53ebb7-215a-40b3-a350-46c4dc7f2e04">

- change password or reboot/reset gateway 

<img width="1409" alt="image" src="https://github.com/l0ad/ubpe-valence-LoRa/assets/2324876/fee82ecf-b125-490f-888b-6ce508f9a07b">







