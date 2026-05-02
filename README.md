
[
    {
        "id": "aa310a30da44b270",
        "type": "tab",
        "label": "EXERCISE 6",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "1c6107c96f94fb48",
        "type": "mqtt-broker",
        "name": "",
        "broker": "host.docker.internal",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "5",
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "9b54e9a184f6977c",
        "type": "mongodb4-client",
        "name": "MongoDB Docker",
        "protocol": "mongodb",
        "hostname": "",
        "port": "",
        "dbName": "smart_campus",
        "appName": "",
        "authSource": "",
        "authMechanism": "DEFAULT",
        "tls": false,
        "tlsCAFile": "",
        "tlsCertificateKeyFile": "",
        "tlsInsecure": false,
        "connectTimeoutMS": "30000",
        "socketTimeoutMS": "0",
        "minPoolSize": "0",
        "maxPoolSize": "100",
        "maxIdleTimeMS": "0",
        "uri": "mongodb://host.docker.internal:27017/smart_campus?directConnection=true",
        "advanced": "{}",
        "uriTabActive": "tab-uri-advanced"
    },
    {
        "id": "189ba0897b95beb2",
        "type": "mqtt-broker",
        "name": "host.docker.internal ",
        "broker": "host.docker.internal",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "5",
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "51348da94613ce7b",
        "type": "http in",
        "z": "aa310a30da44b270",
        "name": "",
        "url": "/api/sensor",
        "method": "post",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 240,
        "y": 200,
        "wires": [
            [
                "cf7a7c177092ca56"
            ]
        ]
    },
    {
        "id": "39053a2fc54a76bc",
        "type": "http response",
        "z": "aa310a30da44b270",
        "name": "response ",
        "statusCode": "200",
        "headers": {},
        "x": 700,
        "y": 200,
        "wires": []
    },
    {
        "id": "cf7a7c177092ca56",
        "type": "mongodb4",
        "z": "aa310a30da44b270",
        "clientNode": "9b54e9a184f6977c",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "insertOne",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 500,
        "y": 200,
        "wires": [
            [
                "39053a2fc54a76bc"
            ]
        ]
    },
    {
        "id": "608aeed2c6f31e36",
        "type": "http in",
        "z": "aa310a30da44b270",
        "name": "",
        "url": "/api/telemetry",
        "method": "get",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 230,
        "y": 280,
        "wires": [
            [
                "c394fc6b5b0e3532"
            ]
        ]
    },
    {
        "id": "c394fc6b5b0e3532",
        "type": "function",
        "z": "aa310a30da44b270",
        "name": "function 1",
        "func": "msg.payload = [{}];\n\nreturn msg",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 420,
        "y": 280,
        "wires": [
            [
                "8c63aa013bd6845b"
            ]
        ]
    },
    {
        "id": "8c63aa013bd6845b",
        "type": "mongodb4",
        "z": "aa310a30da44b270",
        "clientNode": "9b54e9a184f6977c",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "find",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 570,
        "y": 280,
        "wires": [
            [
                "5e2a6e0404b2ed05"
            ]
        ]
    },
    {
        "id": "5e2a6e0404b2ed05",
        "type": "http response",
        "z": "aa310a30da44b270",
        "name": "response ",
        "statusCode": "200",
        "headers": {},
        "x": 720,
        "y": 280,
        "wires": []
    },
    {
        "id": "a9278a0812927dd6",
        "type": "function",
        "z": "aa310a30da44b270",
        "name": "function 2",
        "func": "msg.payload = [\n    { \"sensor_id\": \"ESP32_01\" }, \n    { \"$set\": { \"temperature\": 30.5 } } \n];\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 400,
        "y": 380,
        "wires": [
            [
                "966e833ddf3d6555"
            ]
        ]
    },
    {
        "id": "7c26466088b5574a",
        "type": "http in",
        "z": "aa310a30da44b270",
        "name": "",
        "url": "/api/sensor",
        "method": "put",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 220,
        "y": 380,
        "wires": [
            [
                "a9278a0812927dd6"
            ]
        ]
    },
    {
        "id": "966e833ddf3d6555",
        "type": "mongodb4",
        "z": "aa310a30da44b270",
        "clientNode": "9b54e9a184f6977c",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "updateOne",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 570,
        "y": 380,
        "wires": [
            [
                "e76d521f7a3ba267"
            ]
        ]
    },
    {
        "id": "e76d521f7a3ba267",
        "type": "http response",
        "z": "aa310a30da44b270",
        "name": "response ",
        "statusCode": "200",
        "headers": {},
        "x": 740,
        "y": 380,
        "wires": []
    },
    {
        "id": "27f63146792bb1e6",
        "type": "http response",
        "z": "aa310a30da44b270",
        "name": "response ",
        "statusCode": "200",
        "headers": {},
        "x": 740,
        "y": 480,
        "wires": []
    },
    {
        "id": "30c29be388330843",
        "type": "http in",
        "z": "aa310a30da44b270",
        "name": "",
        "url": "/api/sensor",
        "method": "delete",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 230,
        "y": 480,
        "wires": [
            [
                "81d85915ea2e7cef"
            ]
        ]
    },
    {
        "id": "81d85915ea2e7cef",
        "type": "function",
        "z": "aa310a30da44b270",
        "name": "function 3",
        "func": "msg.payload = { \"humidity\": 60 }; \nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 420,
        "y": 480,
        "wires": [
            [
                "31a4173dec6e2d3c"
            ]
        ]
    },
    {
        "id": "31a4173dec6e2d3c",
        "type": "mongodb4",
        "z": "aa310a30da44b270",
        "clientNode": "9b54e9a184f6977c",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "deleteMany",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 590,
        "y": 480,
        "wires": [
            [
                "27f63146792bb1e6"
            ]
        ]
    },
    {
        "id": "92349e2eee6c9863",
        "type": "global-config",
        "env": [],
        "modules": {
            "node-red-contrib-mongodb4": "3.4.0"
        }
    }
]
