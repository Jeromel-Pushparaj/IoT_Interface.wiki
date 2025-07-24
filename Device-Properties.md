# Device Properties

Below are the standard properties you can use for devices in the registry.  
Each property should be included in the `properties` array of your device JSON object.

## Example Device Registry Entry

```json
{
  "device_id": "device_12",
  "name": "testDevice1",
  "type": "generic",
  "properties": [
    {
      "name": "Power",
      "dataType": "bool",
      "uiType": "toggle",
      "defaultValue": false
    },
    {
      "name": "Brightness",
      "dataType": "string",
      "uiType": "slider",
      "minValue": 0,
      "maxValue": 100,
      "defaultValue": 50
    },
    {
      "name": "Data",
      "dataType": "string",
      "uiType": "live_data",
      "minValue": 0,
      "maxValue": 100,
      "defaultValue": 50
    }
  ]
}
```

## Property Fields

- **name**: The property name (e.g., `Power`, `Brightness`,`Data`)
- **dataType**: Type of data (`bool`, `string`, etc.)
- **uiType**: UI control type (`toggle`, `slider`, `live_data`)
- **defaultValue**: Default value for the property
- **minValue** / **maxValue**: (Optional) Range for numeric/string properties

## How to Use

When registering a device, include the relevant properties in the `properties` array as shown above.  
Refer to this guide to ensure your device registry entries are consistent and compatible with the platform.

---

> Note: To Developer - Add new properties if you have guys added the properties in this project