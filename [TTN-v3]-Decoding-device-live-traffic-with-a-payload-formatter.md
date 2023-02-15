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

#define LEDPIN 32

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
uint8_t LoRaWanResponse[30];
uint8_t payload[44];
static osjob_t sendjob;

// (fake) DS18B20 variables
// ------------------------

float ds1Temp;
float ds2Temp;

// (fake) GPS variables
// --------------------

float latitude;
float longitude;
float altitude;
float course;
float speed;
unsigned long fix;
unsigned long date;
unsigned long hms;
uint8_t sats;
boolean hasFix;

// (fake) DHT variables
// --------------------

float dhtTempValue;
float dhtHygroValue;

// (fake) BMP variables
// --------------------

boolean bmpStatus;
float bmpTempValue;
int bmpPressureValue;

// (fake) Vbat variables
// ---------------------
float vBat;

void readSensors() {
    readDS18B20();
    readDHT11();
    readBMP085();
    readVBat();
    readGPS();
}


void readGPS(){ 
  Serial.println("faking GPS");
  latitude = 44.9014731;
  longitude = 5.1400302;
  altitude = 1086.0;
  course = 180.0;
  speed = 15.15;
  date = 010170;
  hms = 010203;
  sats = 5;
  fix = 0;
  hasFix = true;
}

void readDS18B20(){
    Serial.println("faking DS18B20");
    ds1Temp = -42.42;
    ds2Temp = 42.42;
}

void readDHT11() {
    Serial.println("faking DHT11");
    dhtTempValue = 16.64;
    dhtHygroValue = 19.01;
}

void readBMP085() {
    Serial.println("faking BMP085");
    bmpTempValue = 17.89;
    bmpPressureValue = 24.32;
}

void readVBat() {
    Serial.println("faking VBat");
    vBat = 8.6;
}

void serialPrint() {
    Serial.print("DS18B20 #1 Temp: ");
    Serial.print(ds1Temp);
    Serial.println(" °C");
    Serial.print("DS18B20 #2 Temp: ");
    Serial.print(ds2Temp);
    Serial.println(" °C");
    Serial.print("DHT Hygro: ");
    Serial.print(dhtHygroValue);
    Serial.println(" %");
    Serial.print("DHT Temp: ");
    Serial.print(dhtTempValue);
    Serial.println(" °C");
    Serial.print("BMP Temp: ");
    Serial.print(bmpTempValue);
    Serial.println(" °C");
    Serial.print("BMP Pressure: ");
    Serial.print(bmpPressureValue);
    Serial.println(" Pa");
     Serial.print("VBat: ");
    Serial.print(vBat);
    Serial.println(" V");
    Serial.print("fix: ");
    Serial.println(fix);   
    if (hasFix) 
      Serial.println("GPS Fix");
    else
      Serial.println("No GPS Fix");
    Serial.print("Lat: ");
    Serial.println(latitude);
    Serial.print("Long: ");
    Serial.println(longitude);
    Serial.print("altitude: ");
    Serial.println(altitude);
    Serial.print("sats: ");
    Serial.println(sats);
    Serial.print("time: ");
    Serial.println(hms);
    Serial.print("course: ");
    Serial.println(course);
    Serial.print("speed: ");
    Serial.println(speed); 
}

void payloadUpdate() {

    // time: unsigned short
    // ds#Temp1: float
    // ds#Temp2: float
    // DHT#temp: float
    // DHT#hygro: unsigned char
    // BMP#temp: float
    // BMP#pressure: float
    // gps fix (0/1) : byte
    // gps time: unsigned long  
    // altitude: float  
    // latitude: float
    // longitude: float
    int uptime = (millis()/1000);
    payload[0] = ((uint8_t*)&uptime)[0];
    payload[1] = ((uint8_t*)&uptime)[1];
    payload[2] = ((uint8_t*)&ds1Temp)[0];
    payload[3] = ((uint8_t*)&ds1Temp)[1];
    payload[4] = ((uint8_t*)&ds1Temp)[2];
    payload[5] = ((uint8_t*)&ds1Temp)[3];
    payload[6] = ((uint8_t*)&ds2Temp)[0];
    payload[7] = ((uint8_t*)&ds2Temp)[1];
    payload[8] = ((uint8_t*)&ds2Temp)[2];
    payload[9] = ((uint8_t*)&ds2Temp)[3];
    payload[10] = ((uint8_t*)&dhtTempValue)[0];
    payload[11] = ((uint8_t*)&dhtTempValue)[1];
    payload[12] = ((uint8_t*)&dhtTempValue)[2];
    payload[13] = ((uint8_t*)&dhtTempValue)[3];
    payload[14] = (uint8_t) dhtHygroValue;
    payload[15] = ((uint8_t*)&bmpTempValue)[0];
    payload[16] = ((uint8_t*)&bmpTempValue)[1];
    payload[17] = ((uint8_t*)&bmpTempValue)[2];
    payload[18] = ((uint8_t*)&bmpTempValue)[3]; 
    payload[19] = ((uint8_t*)&bmpPressureValue)[0];
    payload[20] = ((uint8_t*)&bmpPressureValue)[1];
    payload[21] = ((uint8_t*)&bmpPressureValue)[2];
    payload[22] = ((uint8_t*)&bmpPressureValue)[3];    
    payload[23] = (uint8_t) (hasFix?1:0);
    payload[24] = ((uint8_t*)&hms)[0];
    payload[25] = ((uint8_t*)&hms)[1];
    payload[26] = ((uint8_t*)&hms)[2];
    payload[27] = ((uint8_t*)&hms)[3];        
    payload[28] = ((uint8_t*)&altitude)[0];
    payload[29] = ((uint8_t*)&altitude)[1];
    payload[30] = ((uint8_t*)&altitude)[2];
    payload[31] = ((uint8_t*)&altitude)[3];    
    payload[32] = ((uint8_t*)&latitude)[0];
    payload[33] = ((uint8_t*)&latitude)[1];
    payload[34] = ((uint8_t*)&latitude)[2];
    payload[35] = ((uint8_t*)&latitude)[3];
    payload[36] = ((uint8_t*)&longitude)[0];
    payload[37] = ((uint8_t*)&longitude)[1];
    payload[38] = ((uint8_t*)&longitude)[2];
    payload[39] = ((uint8_t*)&longitude)[3];
    payload[40] = ((uint8_t*)&vBat)[0];
    payload[41] = ((uint8_t*)&vBat)[1];
    payload[42] = ((uint8_t*)&vBat)[2];
    payload[43] = ((uint8_t*)&vBat)[3];
}

void setupDebug() {
    Serial.begin(115200);
    // Give time to the serial monitor to pick up
    delay(2500);

    // Use the Blue pin to signal transmission.
    pinMode(LEDPIN, OUTPUT);
    digitalWrite(LEDPIN, LOW);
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

void setup() {
    EEPROM.begin(EEPROM_SIZE);
    setupDebug();
    Serial.println("Init...");
    setupLMIC();
    Serial.println("frame counter (at reset) #"+String(LMIC.seqnoUp));

    // Start job, will fire up also the join
    doSend(&sendjob);
}

void subLoop() {
    readSensors();
    payloadUpdate();
    serialPrint();
}

void os_getDevEui(u1_t *buf) {}
void os_getArtEui(u1_t *buf) {}
void os_getDevKey(u1_t *buf) {}

void doSend(osjob_t *j) {    
    subLoop();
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
        
        digitalWrite(LEDPIN, HIGH);   
    }
    // Next TX is scheduled after TX_COMPLETE event.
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
        digitalWrite(LEDPIN, LOW);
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

> Every 2 minutes, it sends an uplink packet using SF9 spread factor, with a 44 bytes payload containing serialized fake sensor data (to be further decoded and displayed on a dashboard)

:warning: the `Fcnt` field (_frame counter_, called `Seq_no_up` in LMIC) is stored in EEPROM after each successful transmission. As EEPROM is not erased when reflashing device, `Fcnt` is always increasing. By default, TTN rejects packets that are out of sequence. In particular cases when reflashing the device causes EEPROM to be erased, a flag must be set under TTN device settings. This flag is called `Resets frame counters` and can be found on device section under `Network Layer` -> `advanced MAC settings` sub-section.

## Viewing live data

Live data can be seen under `Live data` section of device page:

![TTN-DevLiveData-01](https://user-images.githubusercontent.com/2324876/219120294-aa5d8e50-b6fa-4674-8bdd-dcf4eaf37545.jpg)

If device is correctly registered with the application, its live data (among all other registered devices) can be seen on the `Live data` section of application page:

![TTN-DevLiveData-02](https://user-images.githubusercontent.com/2324876/219121149-314108e4-fac9-4cab-aec9-5a44bd9cecde.jpg)

Selecting a particular message makes related event popping up, as a JSON object:

```json
{
  "name": "as.up.data.forward",
  "time": "2023-02-15T18:32:24.748928506Z",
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
      "as:up:01GSB5JSD790F9VDRYDRMEYVXW",
      "gs:conn:01GSAQRDR94P67SK26DBQ5PREA",
      "gs:up:host:01GSAQRDRCAF355XJT6ZK6M3Z3",
      "gs:uplink:01GSB5JS6SAY0YTWKFZZ90J54J",
      "ns:uplink:01GSB5JS6T9MKQCT7FS1KRW3NQ",
      "rpc:/ttn.lorawan.v3.GsNs/HandleUplink:01GSB5JS6TNNY598XJAYWSPD4P",
      "rpc:/ttn.lorawan.v3.NsAs/HandleUplink:01GSB5JSD6G97YJSJK31MQCFGV"
    ],
    "received_at": "2023-02-15T18:32:24.742702661Z",
    "uplink_message": {
      "f_port": 1,
      "f_cnt": 53,
      "frm_payload": "AgAUrinCFK4pQrgehUETuB6PQRgAAAABgxAAAADAh0QcmzNCIXukQJqZCUE=",
      "rx_metadata": [
        {
          "gateway_ids": {
            "gateway_id": "iut-valence-ttn-gw-02",
            "eui": "B827EBFFFEBB2805"
          },
          "time": "2023-02-15T18:32:24.519792282Z",
          "timestamp": 1944381180,
          "rssi": -102,
          "channel_rssi": -102,
          "snr": 1.75,
          "uplink_token": "CiMKIQoVaXV0LXZhbGVuY2UtdHRuLWd3LTAyEgi4J+v//rsoBRD8zZOfBxoMCLjKtJ8GEPHEqoACIOCQmbHLrwM=",
          "channel_index": 2,
          "received_at": "2023-02-15T18:32:24.537567857Z"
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
        "frequency": "868500000",
        "timestamp": 1944381180,
        "time": "2023-02-15T18:32:24.519792282Z"
      },
      "received_at": "2023-02-15T18:32:24.538278087Z",
      "consumed_airtime": "0.349184s",
      "network_ids": {
        "net_id": "000013",
        "tenant_id": "ttn",
        "cluster_id": "eu1",
        "cluster_address": "eu1.cloud.thethings.network"
      }
    }
  },
  "correlation_ids": [
    "as:up:01GSB5JSD790F9VDRYDRMEYVXW",
    "gs:conn:01GSAQRDR94P67SK26DBQ5PREA",
    "gs:up:host:01GSAQRDRCAF355XJT6ZK6M3Z3",
    "gs:uplink:01GSB5JS6SAY0YTWKFZZ90J54J",
    "ns:uplink:01GSB5JS6T9MKQCT7FS1KRW3NQ",
    "rpc:/ttn.lorawan.v3.GsNs/HandleUplink:01GSB5JS6TNNY598XJAYWSPD4P",
    "rpc:/ttn.lorawan.v3.NsAs/HandleUplink:01GSB5JSD6G97YJSJK31MQCFGV"
  ],
  "origin": "ip-10-100-6-44.eu-west-1.compute.internal",
  "context": {
    "tenant-id": "CgN0dG4="
  },
  "visibility": {
    "rights": [
      "RIGHT_APPLICATION_TRAFFIC_READ"
    ]
  },
  "unique_id": "01GSB5JSDCKDVW9C4EYFXTZZHT"
}
```

>💡 This event can also be retrieved directly from the MQTT broker

This event contains all data associated with the message:

- when it has been recorded by TTN
- how it has been transmitted (frequency, spread factor, ...)
- by which gateways it has been received/forwarded (with link quality and gateway info)
- its content, particularly *frame counter* and *frame payload:

```json
"f_cnt": 53,
"frm_payload": "AgAUrinCFK4pQrgehUETuB6PQRgAAAABgxAAAADAh0QcmzNCIXukQJqZCUE=",
```




- 