This section describes how to decode device live traffic, with an example.

## Prerequisites

Before going further, it is assumed that:
 - an application has been created 
 - a device has been registered to the application, using ABP authentication method (refer to this page)
 - the device is in range of a gateway connected to TTN (not necessarily one registered by the organization that owns the application)

Here, application and device are supposed to be the ones previously created/registered (refer to this page for the application, and to this page for the device)

![TTN-RegisterDev-05](https://user-images.githubusercontent.com/2324876/219114087-7cf46229-fd38-485c-874f-b3506af55137.jpg)

## Flashing the device with example code

⚠️ The following code is given for testing purpose and is tailored for an `TTGO-ESP32-LoRa-Oled-V1` board. It uses the `LMIC` LoRaWan library to send uplink packets to TTN.

```c
#include <Arduino.h>

#include <EEPROM.h>

// MCCI LoRaWAN LMIC by IBM, ... (v4.1.1)
#include "lmic.h"

#include <hal/hal.h>

// EEPROM constants
// ----------------

// EEPROM size (bytes to allocate)
#define EEPROM_SIZE 4

// EEPROM address for SEQNOUP field (LMIC-related)
#define EEPROM_SEQNOUP_ADDR 0

// LoRa pins (board dependant)
// ---------------------------

const lmic_pinmap lmic_pins = {
    .nss = 18,
    .rxtx = LMIC_UNUSED_PIN,
    .rst = 14,
    .dio = {26, 33, 32} 
};

// LoRaWAN constants
// -----------------

// Delay between 2 transmissions (in seconds)
#define LORAWAN_TX_DELAY 120

// Automatic Data Rate 
#define LORAWAN_TX_ADR false

// Spread Factor
#define LORAWAN_TX_SF SF9

// Tx Power (up to 14)
#define LORAWAN_TX_POWER 14  

// NSWKEY, MSB
static u1_t NWKSKEY[16] = {0x8F, 0xD9, 0x61, 0xA3, 0x9A, 0x8C, 0x71, 0x0D, 0x94, 0x4D, 0x29, 0xFE, 0xDB, 0x84, 0x91, 0x38};

// APPSKEY, MSB
static u1_t APPSKEY[16] = {0x3C, 0x1F, 0xF5, 0xEC, 0x4A, 0xF3, 0x49, 0x58, 0xD7, 0x92, 0x0E, 0x17, 0x33, 0xFB, 0x05, 0x03};

// DEVADDR, hex
static u4_t DEVADDR = 0x260B1D3D; 

// LoRaWan variables
// -----------------

// Rx buffer size
#define LORAWAN_RX_BUFFER_SIZE 30

// Rx buffer
uint8_t LoRaWanResponse[LORAWAN_RX_BUFFER_SIZE];

// Tx buffer size
#define LORAWAN_TX_BUFFER_SIZE 10

// Tx buffer
uint8_t payload[LORAWAN_TX_BUFFER_SIZE];

// (LMIC header required)
static osjob_t sendjob;
void os_getDevEui(u1_t *buf) {}
void os_getArtEui(u1_t *buf) {}
void os_getDevKey(u1_t *buf) {}

// (fake) sensor variables
// -----------------------

float temperature = 16.64;
float humidity = 42;


void setup() {

    EEPROM.begin(EEPROM_SIZE);
    setupSerial();
    Serial.println("Init...");
    setupLMIC();
    Serial.println("frame counter (at reset) #"+String(LMIC.seqnoUp));

    // Start job, will fire up also the join
    doSend(&sendjob);
}

void setupSerial() {

    Serial.begin(115200);
    // Give time to the serial monitor to pick up
    delay(2500);
}

void setupLMIC() {

    os_init();

    // Reset the MAC state. Session and pending data transfers will be discarded.
    LMIC_reset();
    LMIC_setClockError(MAX_CLOCK_ERROR * 1 / 100);

    // Set up the channels to the defaults of most gateways
    LMIC_setupChannel(0, 868100000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(1, 868300000, DR_RANGE_MAP(DR_SF12, DR_SF7B), BAND_CENTI); // g-band
    LMIC_setupChannel(2, 868500000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(3, 867100000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(4, 867300000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(5, 867500000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(6, 867700000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(7, 867900000, DR_RANGE_MAP(DR_SF12, DR_SF7), BAND_CENTI);  // g-band
    LMIC_setupChannel(8, 868800000, DR_RANGE_MAP(DR_FSK, DR_FSK), BAND_MILLI);   // g2-band

    LMIC_setSession (0x1, DEVADDR, NWKSKEY, APPSKEY);
    
    // Disable link check validation
    LMIC_setLinkCheckMode(0);

    //Disable ADR (avoid downlink messages to adjust DR)
    LMIC_setAdrMode(LORAWAN_TX_ADR);
    
    // TTN uses SF9 for its RX2 window.
    LMIC.dn2Dr = DR_SF9;

    // Set data rate and transmit power for uplink (note: txpow seems to be ignored by the library)
    LMIC_setDrTxpow(LORAWAN_TX_SF, LORAWAN_TX_POWER);

    // Restore frame counter from EEPROM (add 1 to avoid issues if last frame did not ship)
    LMIC.seqnoUp = EEPROM.read(EEPROM_SEQNOUP_ADDR) + 1;    
}

void doSend(osjob_t *j) {    
    
    payloadUpdate();
    serialPrint();
  
    os_setTimedCallback(&sendjob, os_getTime() + sec2osticks(LORAWAN_TX_DELAY), doSend);

    // Check if there is not a current TX/RX job running
    if (LMIC.opmode & OP_TXRXPEND)
        Serial.println(F("OP_TXRXPEND, not sending")); 
    else {
        // Prepare upstream data transmission at the next possible time.
        LMIC_setTxData2(1, payload, sizeof(payload), 0);
        
        EEPROM.write(EEPROM_SEQNOUP_ADDR, LMIC.seqnoUp);
        EEPROM.commit();        
                
        Serial.println("Sending uplink packet..." + String(LMIC.seqnoUp));         
    }
    // Next TX is scheduled after TX_COMPLETE event.
}

void sensorUpdate() {

    // Make temperature vary in [-0.25, 0.25] range
    temperature = temperature + (random(0, 5) / 10.0) - 0.25;

    // Make humidity vary in [-1, 1] range
    humidity = humidity + (random(0, 2) - 1);
}

void serialPrint() {

    Serial.print("Temperature: ");
    Serial.print(temperature);
    Serial.println(" °C");
    
    Serial.print("Humidity: ");
    Serial.print(humidity);
    Serial.println(" %");
}

void payloadUpdate() {

    // time: unsigned short
    // temperature: float
    // humidity: float
    int uptime = (millis()/1000);
    payload[0] = ((uint8_t*)&uptime)[0];
    payload[1] = ((uint8_t*)&uptime)[1];

    payload[2] = ((uint8_t*)&temperature)[0];
    payload[3] = ((uint8_t*)&temperature)[1];
    payload[4] = ((uint8_t*)&temperature)[2];
    payload[5] = ((uint8_t*)&temperature)[3];
    
    payload[6] = ((uint8_t*)&humidity)[0];
    payload[7] = ((uint8_t*)&humidity)[1];
    payload[8] = ((uint8_t*)&humidity)[2];
    payload[9] = ((uint8_t*)&humidity)[3];
}

void onEvent(ev_t ev) {

    Serial.print(os_getTime());
    Serial.print(": ");
    
    switch (ev)
    {
    case EV_TXCOMPLETE:
        Serial.println(F("EV_TXCOMPLETE (includes waiting for RX windows)"));

        if (LMIC.txrxFlags & TXRX_ACK)
            Serial.println(F("Received ack"));
      
        if (LMIC.dataLen) {
            // data received in rx slot after tx
            Serial.print(F("Data Received: "));
            Serial.write(LMIC.frame + LMIC.dataBeg, LMIC.dataLen);
            Serial.println();
            Serial.println(LMIC.rssi);
        }
        break;
    case EV_JOINING:
        Serial.println(F("EV_JOINING: -> Joining..."));
        break;
    case EV_JOINED:
        Serial.println(F("EV_JOINED"));
        // Disable link check validation (automatically enabled during join, but not supported by TTN at this time).
        LMIC_setLinkCheckMode(0);
        break;
    case EV_RXCOMPLETE:
        // data received in ping slot
        Serial.println(F("EV_RXCOMPLETE"));
        break;
    case EV_LINK_DEAD:
        Serial.println(F("EV_LINK_DEAD"));
        break;
    case EV_LINK_ALIVE:
        Serial.println(F("EV_LINK_ALIVE"));
        break;
    default:
        Serial.println(F("Unknown event"));
        break;
    }
}

void loop() {
    os_runloop_once();
}
```

The purpose of this document is not to explain this code in details, but rather what it does:

> Every 2 minutes, it sends an uplink packet using SF9 spread factor, with a 10 bytes payload containing serialized uptime and randomly updated fake sensor data (to be further decoded and displayed on a dashboard).

:warning: the `Fcnt` field (_frame counter_, called `Seq_no_up` in LMIC) is stored in EEPROM after each successful transmission. As EEPROM is not erased when reflashing device, `Fcnt` is always increasing. By default, TTN rejects packets that are out of sequence. In particular cases when reflashing the device causes EEPROM to be erased, a flag must be set under TTN device settings. This flag is called `Resets frame counters` and can be found on device section under `Network Layer` -> `advanced MAC settings` sub-section.


Below is a serail output after device reset:

```
08:18:06.102 -> Init...
08:18:06.204 -> frame counter (at reset) #67
08:18:06.204 -> Temperature: 16.64 °C
08:18:06.204 -> Humidity: 42.00 %
08:18:06.204 -> 159499: Unknown event
08:18:06.204 -> Sending uplink packet...68
08:18:08.377 -> 299668: EV_TXCOMPLETE (includes waiting for RX windows)
```
## Viewing live data

Live data can be seen under `Live data` section of device page:

![TTN-DevLiveData-01](https://user-images.githubusercontent.com/2324876/219295595-11880ecb-dd4e-4fa3-832a-4ff59ff9bb73.jpg)

If device is correctly registered with the application, its live data (among all other registered devices) can be seen on the `Live data` section of application page:

![TTN-DevLiveData-02](https://user-images.githubusercontent.com/2324876/219295609-33c44792-06fd-4f7e-9417-29742ac8af6f.jpg)

Selecting a particular message makes related event popping up, as a JSON object:

```json
{
  "name": "as.up.data.forward",
  "time": "2023-02-16T07:18:06.713124824Z",
  "identifiers": [
    {
      "device_ids": {
        "device_id": "eui-0000000000000001",
        "application_ids": {
          "application_id": "iut-valence-ubpe-hao"
        },
        "dev_eui": "0000000000000001",
        "dev_addr": "260B1D3D"
      }
    }
  ],
  "data": {
    "@type": "type.googleapis.com/ttn.lorawan.v3.ApplicationUp",
    "end_device_ids": {
      "device_id": "eui-0000000000000001",
      "application_ids": {
        "application_id": "iut-valence-ubpe-hao"
      },
      "dev_eui": "0000000000000001",
      "dev_addr": "260B1D3D"
    },
    "correlation_ids": [
      "as:up:01GSCHCTKP1XMGD1RDYXP1S9M1",
      "gs:conn:01GSAQRDR94P67SK26DBQ5PREA",
      "gs:up:host:01GSAQRDRCAF355XJT6ZK6M3Z3",
      "gs:uplink:01GSCHCTBSEAHBDQBVW102R4F4",
      "ns:uplink:01GSCHCTCMT744EN1X1HYPCC7G",
      "rpc:/ttn.lorawan.v3.GsNs/HandleUplink:01GSCHCTCMBSKMP5TQ45VP2168",
      "rpc:/ttn.lorawan.v3.NsAs/HandleUplink:01GSCHCTKNAEH4X9NWJM1A8W1H"
    ],
    "received_at": "2023-02-16T07:18:06.709910068Z",
    "uplink_message": {
      "f_port": 1,
      "f_cnt": 67,
      "frm_payload": "AgC4HoVBAAAoQg==",
      "rx_metadata": [
        {
          "gateway_ids": {
            "gateway_id": "iut-valence-ttn-gw-02",
            "eui": "B827EBFFFEBB2805"
          },
          "time": "2023-02-16T07:18:06.347375135Z",
          "timestamp": 641548828,
          "rssi": -103,
          "channel_rssi": -103,
          "snr": 2,
          "uplink_token": "CiMKIQoVaXV0LXZhbGVuY2UtdHRuLWd3LTAyEgi4J+v//rsoBRCchPWxAhoMCK6xt58GEKnL77UBIOD6qPrV6A0=",
          "channel_index": 1,
          "received_at": "2023-02-16T07:18:06.381412777Z"
        }
      ],
      "settings": {
        "data_rate": {
          "lora": {
            "bandwidth": 125000,
            "spreading_factor": 9,
            "coding_rate": "4/5"
          }
        },
        "frequency": "868300000",
        "timestamp": 641548828,
        "time": "2023-02-16T07:18:06.347375135Z"
      },
      "received_at": "2023-02-16T07:18:06.484150648Z",
      "consumed_airtime": "0.205824s",
      "network_ids": {
        "net_id": "000013",
        "tenant_id": "ttn",
        "cluster_id": "eu1",
        "cluster_address": "eu1.cloud.thethings.network"
      }
    }
  },
  "correlation_ids": [
    "as:up:01GSCHCTKP1XMGD1RDYXP1S9M1",
    "gs:conn:01GSAQRDR94P67SK26DBQ5PREA",
    "gs:up:host:01GSAQRDRCAF355XJT6ZK6M3Z3",
    "gs:uplink:01GSCHCTBSEAHBDQBVW102R4F4",
    "ns:uplink:01GSCHCTCMT744EN1X1HYPCC7G",
    "rpc:/ttn.lorawan.v3.GsNs/HandleUplink:01GSCHCTCMBSKMP5TQ45VP2168",
    "rpc:/ttn.lorawan.v3.NsAs/HandleUplink:01GSCHCTKNAEH4X9NWJM1A8W1H"
  ],
  "origin": "ip-10-100-12-214.eu-west-1.compute.internal",
  "context": {
    "tenant-id": "CgN0dG4="
  },
  "visibility": {
    "rights": [
      "RIGHT_APPLICATION_TRAFFIC_READ"
    ]
  },
  "unique_id": "01GSCHCTKSNHJHWSR98CT0ZWJH"
}
```

>💡 This event can also be retrieved directly from the MQTT broker

This event contains all data associated with the message:

- when it has been recorded by TTN
- how it has been transmitted (frequency, spread factor, ...)
- by which gateways it has been received/forwarded (with link quality and gateway info)
- its content, particularly *frame counter* and *frame payload:

```json
"f_cnt": 67,
      "frm_payload": "AgC4HoVBAAAoQg==",
```

Payload contains the payload buffer filled in device code, encoded using [Base64](https://en.wikipedia.org/wiki/Base64).

It can be easily decoded using this [online tool](https://cryptii.com/pipes/base64-to-hex) to `02 00 b8 1e 85 41 00 00 28 42`:

With the help of this [other online tool](https://www.scadacore.com/tools/programming-calculators/online-hex-converter/), individual typed values can be retrieved:

- the first 2 bytes (`02 00`) are uptime serialized form (*Little-Endian*) : `2s`
- the following 4 bytes (`b8 1e 85 41`) are temperature serialized form (*Little-Endian*) : `16.64`
- the last 4 bytes (`00 00 28 42`) are humidity serialized form (*Little-Endian*) : `42`

## Decoding incoming data with a device payload formatter

From the device home page, select `Payload Formatter` (top banner), and then set `custom Javascript Formatter` as formatter type

![TTN-DevPayloadFormatter-01](https://user-images.githubusercontent.com/2324876/219299847-f694d3b2-7767-41ad-bd73-75850b52114e.jpg)

💡 When all devices within an application share the same payload format, it is possible to set the payload formatter globally at application level (`Payload Formatter` field default value)

Then fill the `Formatter code` field below with the following formatter code that deserializes payload buffer to retrieve individual values and embeds them in a JSON object (mandatory):

```javascript
function decodeUplink(input) {
  return {
    data: Decoder(input.bytes, input.fPort),
    warnings: [],
    errors: []
  };
}

// Decode a Little-Endian serialized float value
// see https://gist.github.com/kg/2192799
function decodeFloat(bytes, offset) {
 var totalBits = 32;

 var binary = "";
 for (var i = 0, l = 4; i < l; i++) {
   var bits = bytes[offset+i].toString(2);
   while (bits.length < 8) 
     bits = "0" + bits;

   binary = bits + binary;
 }

 var sign = (binary.charAt(0) == '1')?-1:1;
 var exponent = parseInt(binary.substr(1, 8), 2) - 127;
 var significandBase = binary.substr(1 + 8, 23);
 var significandBin = '1'+significandBase;
 var i = 0;
 var val = 1;
 var significand = 0;

 if (exponent == -127) {
     if (significandBase.indexOf('1') == -1)
         return 0;
     else {
         exponent = -126;
         significandBin = '0'+significandBase;
     }
 }

 while (i < significandBin.length) {
     significand += val * parseInt(significandBin.charAt(i));
     val = val / 2;
     i++;
 }

 return sign * significand * Math.pow(2, exponent);
}

// Decode a Little-Endian serialized short value
function decodeShort(bytes, offset) {
 return 256*bytes[offset+1] + bytes[offset];
}

// Decode an array of bytes into an JSON object.
//  - fPort contains the LoRaWAN fPort number
//  - bytes is an array of bytes, e.g. [225, 230, 255, 0]
//  - variables contains the device variables e.g. {"calibration": "3.5"} (both the key / value are of type string)
// function must return an object, e.g. {"temperature": 22.5}

function Decoder(bytes, port) {
 return {
         "sys_time": decodeShort(bytes,0),
         "temperature": parseFloat(decodeFloat(bytes, 2).toFixed(1)),
         "humidity": parseFloat(decodeFloat(bytes, 6).toFixed(1)),       
        };
}
```

The formatter code can be locally tested by providing a payload in the `Byte payload` field (right) and by secting `Test decoder`:

![TTN-DevPayloadFormatter-02](https://user-images.githubusercontent.com/2324876/219302089-ddec506f-fdb3-42a8-9366-137270b5262c.jpg)

Any further incoming message will be automatically decoded, as shown on application live data below:

![TTN-DevPayloadFormatter-03](https://user-images.githubusercontent.com/2324876/219302781-e022b901-57aa-48b9-9cd4-a4bca0b88906.jpg)

This also appears in event JSON object, with an extra `decoded_payload` field under `uplink_message` (fields are alphabetically sorted, but it doesn't matter):

```javascript
"uplink_message": {
      "f_port": 1,
      "f_cnt": 71,
      "frm_payload": "AgC4HoVBAAAoQg==",
      "decoded_payload": {
        "humidity": 42,
        "sys_time": 2,
        "temperature": 16.6
      },
```