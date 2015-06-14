Welcome to the Pi2TelemetryWithGpio wiki!

This sample shows how to send telemetry data from sensor running on Pi2 board as Windows Universal Application on Windows 10. Data is sent to Azure Service Bus ingress queue by using of Service Bus Open SDK.

Telemetry data sent by this application is consumed in Azure LogicApp project (https://github.com/daenetCorporation/LogicApp-DeviceConnectorSample/wiki) which shows how to create API poll trigger (connector), which consumes telemetry data from RaspberryPi2 board.




