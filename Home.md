<a name="Overview"></a>
## 1. Overview  

**cc-bnp** allows you to interact with TI's CC254X BLE network processor (BNP) on node.js via *TI BLE Vendor-Specific HCI Command APIs*. Each Command API is in an asynchronous manner and supports both err-back callback style and promise-style.  

**cc-bnp** let you get rid of multiple *Vendor-Specific Events* handling of each command. **cc-bnp** gathers the multiple responses up, and finally passes the result to the Command API callback. With **cc-bnp**, it's easy and fun in designing BLE applications on node.js.  

<br />
<a name="BNP"></a>
## 2. BLE Network Processor (BNP)  

The following diagram shows the scenario when CC254X operates as a BNP. In this case, the controller and host are implemented together on CC2540/41, and the application can be externally developed on an application processor (e.g., another mcu or PC). The application and profiles can communicate with BNP through TI's vendor-specific HCI commands upon an UART interface.  

![Network Processor Configuration](https://github.com/bluetoother/documents/blob/master/cc-bnp/bnp.png)

<br />
<a name="Installation"></a>
## 3. Installation

> $ npm install cc-bnp --save

<br />
<a name="Usage"></a>
## 4. Usage

To begin with **cc-bnp**, you must firstly set up the serial port and initialize the BNP with a given role. To do this, simply call the [.init()](#init) method:

```javascript
    var ccbnp = require('cc-bnp');
    var cfg = {
        path: '/dev/ttyUSB0'
    };

    ccbnp.on('ready', function () {
        console.log('Initialization completes.');
    });

    ccbnp.init(cfg, 'central');
```

Here are some [examples](https://github.com/hedywings/cc-bnp/blob/master/examples/ble_connect.js).


