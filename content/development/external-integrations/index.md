+++
title = "External Integrations"
description = "Cockpit External Integrations documentation."
date = 2026-05-07T10:32:32+02:00
template = "docs/page.html"
sort_by = "weight"
weight = 10
draft = false

[extra]
lead = ''
toc = true
top = false
+++

## Informing Cockpit of Features

External applications and services can share a variety of integration features with Cockpit using a HTTP server.

It should include a [`register_service`](https://blueos.cloud/docs/latest/development/extensions/#web-interface-http-server) JSON endpoint, with a path to a Cockpit-focused JSON endpoint, e.g.

`/register_service`
```json
{
   ...
   "extras":{
      "cockpit":"/cockpit_extras.json"
   }
}
```

This is often relevant for [BlueOS Extensions](https://blueos.cloud/docs/stable/development/extensions/) that need active interaction while the vehicle is being operated, but can also be provided by programs on the Cockpit host computer, or via the internet (for operating conditions where that is viable).

The following functionalities can be added by configuring the `cockpit_extras.json` file:
- Integrating custom iframe widgets
- Adding custom [Actions](@/usage/advanced/index.md#cockpit-actions-1)
- Automatically suggesting joystick mappings
- Offering a WebSocket connection

Cockpit reads the file when it connects to the vehicle, from the path given in `extras.cockpit`, relative to the extension's address.
If any part of the file is invalid, Cockpit ignores all of it and only logs an error to its console.

Keys for the `cockpit_extras.json` file are typed in `lowerCamelCase`. We recommend to type id values in `kebab-case`.

```json
{
   "myKey": "Blue Boat",
   "myId": "blue-boat"
}
```

### Minimal configuration
A minimal `cockpit_extras.json` file can be seen below. This file does not add any extra functionality yet.

| Attribute                 | Type     | Required | Note                                                                                                          |
|---------------------------|----------|----------|---------------------------------------------------------------------------------------------------------------|
| `targetCockpitApiVersion` | `string` | yes      | Use `"1.0.0"`. Not checked yet                                                                                |
| `targetSystem`            | `string` | yes      | Use `"Cockpit"`                                                                                               |
| `widgets`                 | `array`  | no       | An array containing [iframe widget configuration](#iframe-widget-configuration) objects                       |
| `actions`                 | `array`  | no       | An array containing  [action configuration](#cockpit-action-configuration)  objects                           |
| `joystickSuggestions`     | `array`  | no       | An array containing  [joystick mapping suggestion group](#joystick-mapping-suggestion-configuration)  objects |
| `webSockets`              | `array`  | no       | An array containing [WebSocket connection configuration](#websocket-connection-configuration) objects         |

`cockpit_extras.json`
```json
{
   "targetSystem":"Cockpit",
   "targetCockpitApiVersion":"1.0.0"
}
```

### iframe Widget configuration
You can add iframe widgets to Cockpit based on your BlueOS Extension by adding a widget configuration.

| Attribute                   | Type      | Required | Note                                                                                                  |
|-----------------------------|-----------|----------|-------------------------------------------------------------------------------------------------------|
| `name`                      | `string`  | yes      | Shown in the edit mode widget list                                                                    |
| `iframeUrl`                 | `string`  | yes      | A full URL, or a path when `useExtensionPathAsBaseUrl` is set                                         |
| `iconUrl`                   | `string`  | yes      | A URL (or path) for the icon displayed in edit mode when adding this widget                           |
| `collapsibleContainerName`  | `string`  | no       | Adds a collapsible title bar with this name                                                           |
| `version`                   | `string`  | no       |                                                                                                       |
| `startCollapsed`            | `boolean` | no       |                                                                                                       |
| `useExtensionPathAsBaseUrl` | `boolean` | no       | Makes `iframeUrl` relative to the extension. Only works for extensions with `works_in_relative_paths` |
| `contentZoom`               | `number`  | no       | Page zoom, from `0.25` to `3`. Defaults to `1`                                                        |
| `scaleContentWithWidget`    | `boolean` | no       | Zooms the page with the widget's width. Defaults to `true`                                            |

`cockpit_extras.json`
```json
{
   ...
   "widgets":[
      {
         "name":"ExternalWidgetName",
         "iframeUrl":"/path/to/widget/page",
         "iconUrl":"/path/to/widget/icon.png",
         "collapsibleContainerName": "ContainerName",
         "version":"1.3.8",
         "startCollapsed": true,
         "useExtensionPathAsBaseUrl": true
      }
   ]
}
```

### Cockpit Action configuration
You can add [Cockpit Actions](@/usage/advanced/index.md#cockpit-actions-1) based on your BlueOS Extension by adding an action configuration. This will
make the Actions available in Cockpit. 

{{ easy_image(src="action-preview", width=650, center=true) }}

The action configuration follows a structure as seen below with some differences for each
type of action.

| Attribute | Type     | Required | Note                                                                                                                                                                  |
|-----------|----------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`      | `string` | yes      |                                                                                                                                                                       |
| `name`    | `string` | yes      |                                                                                                                                                                       |
| `type`    | `string` | yes      | Allowed types: "mavlink-message", "http-request", "javascript"                                                                                                        |
| `config`  | `object` | yes      | A [MAVLink](#mavlink-message-action-configuration), [HTTP](#http-request-action-configuration) or [JavaScript](#javascript-action-configuration) action configuration |
| `version` | `string` | no       |                                                                                                                                                                       |

`cockpit_extras.json`
```json
{
   ...
   "actions": [
      {
         "id": "unique-action-id",
         "name": "ActionName",
         ...
         "version": "1.0.0"
      }
   ]
}
```
#### MAVLink Message Action configuration
| Attribute       | Type     | Required | Note                                                            |
|-----------------|----------|----------|-----------------------------------------------------------------|
| `name`          | `string` | yes      |                                                                 |
| `messageType`   | `string` | yes      | A MAVLink message name, e.g. `COMMAND_LONG` or `MANUAL_CONTROL` |
| `messageConfig` | `string` | yes      | The message fields, as a JSON string                            |

`cockpit_extras.json`
```json
{
   ...
   "actions": [
      {
         "id": "unique-action-id",
         "name": "ActionName",
         "type": "mavlink-message",
         "config": {
            "name": "ActionName",
            "messageType": "COMMAND_LONG",
            "messageConfig": "{\"target_system\":1,\"target_component\":1,\"command\":{\"type\":\"MAV_CMD_DO_SET_SERVO\"},\"confirmation\":0,\"param1\":9,\"param2\":1900,\"param3\":0,\"param4\":0,\"param5\":0,\"param6\":0,\"param7\":0}"
         },
         "version": "1.0.0"
      }
   ]
}
```

#### HTTP Request Action configuration
| Attribute   | Type     | Required | Note                                                                                        |
|-------------|----------|----------|---------------------------------------------------------------------------------------------|
| `name`      | `string` | yes      |                                                                                             |
| `url`       | `string` | yes      | You can use the `{{ vehicle-address }}` parameter to automatically load the correct address |
| `method`    | `string` | yes      | Allowed methods: "GET", "POST", "PUT", "DELETE", "PATCH"                                    |
| `headers`   | `object` | yes      |                                                                                             |
| `urlParams` | `object` | yes      |                                                                                             |
| `body`      | `string` | yes      | Make sure to escape your quotes                                                             |

`cockpit_extras.json`
```json
{
   ...
   "actions": [
      {
         "id": "unique-action-id",
         "name": "ActionName",
         "type": "http-request",
         "config": {
            "name": "ActionName",
            "url": "http://{{ vehicle-address }}/extensionv2/myextension/api/speed",
            "method": "POST",
            "headers": {
               "Content-Type": "application/json"
            },
            "urlParams": {},
            "body": "{\"speed\":10}"
         },
         "version": "1.0.0"
      }
   ]
}
```

#### JavaScript Action configuration
| Attribute | Type     | Required | Note                            |
|-----------|----------|----------|---------------------------------|
| `name`    | `string` | yes      |                                 |
| `code`    | `string` | yes      | Make sure to escape your quotes |


`cockpit_extras.json`
```json
{
   ...
   "actions": [
      {
         "id": "unique-action-id",
         "name": "ActionName",
         "type": "javascript",
         "config": {
            "name": "ActionName",
            "code": "console.log(\"Something useful!\")"
         },
         "version": "1.0.0"
      }
   ]
}
```

### Joystick Mapping Suggestion configuration
BlueOS extensions can suggest joystick button mappings to the user.

{{ easy_image(src="joystick-mapping", width=650, center=true) }}

When suggestions are available, a modal pops up showing them organized by extension and by group. Users can apply suggestions one by one or all at once, and can also ignore suggestions they don't want.

Each joystick profile tracks its own set of applied and ignored suggestions independently.

#### Joystick Mapping Suggestion Group
[Joystick Mapping Suggestions](#joystick-mapping-suggestion) must be contained in a Joystick Mapping Suggestion Group. This allows you to suggest multiple mappings based on what hardware is connected for example.

| Attribute                  | Type     | Required | Note                                                                                                  |
|----------------------------|----------|----------|-------------------------------------------------------------------------------------------------------|
| `id`                       | `string` | yes      |                                                                                                       |
| `name`                     | `string` | yes      |                                                                                                       |
| `description`              | `string` | no       |                                                                                                       |
| `buttonMappingSuggestions` | `array`  | yes      | An array containing [Joystick Mapping Suggestion Configuration](#joystick-mapping-suggestion) objects |
| `targetVehicleTypes`       | `array`  | no       |                                                                                                       |
| `version`                  | `string` | no       |                                                                                                       |

`cockpit_extras.json`
```json
{
   ...
   "joystickSuggestions": [
      {
         "id": "my-useful-extension",
         "name": "My Descriptive Name",
         "description": "An informative description describing the suggestion group",
         "buttonMappingSuggestions": [
            ...
         ],
         "targetVehicleTypes": [
            "model-id-one",
            "model-id-two"
         ],
         "version": "0.0.0"
      }
   ]
}
```

#### Joystick Mapping Suggestion
| Attribute        | Type     | Required | Note                                                                                                              |
|------------------|----------|----------|-------------------------------------------------------------------------------------------------------------------|
| `id`             | `string` | yes      |                                                                                                                   |
| `actionProtocol` | `string` | yes      | Allowed values: "cockpit-modifier-key", "mavlink-manual-control", "cockpit-action", "data-lake-variable", "other" |
| `actionName`     | `string` | yes      |                                                                                                                   |
| `actionId`       | `string` | yes      |                                                                                                                   |
| `button`         | `number` | yes      |                                                                                                                   |
| `modifierKey`    | `string` | yes      | Allowed values: "regular", "shift"                                                                                |
| `description`    | `string` | no       |                                                                                                                   |

`cockpit_extras.json`
```json
{
   ...
   "joystickSuggestions": [
      {
         "id": "my-useful-extension",
         "name": "My Descriptive Name",
         "description": "An informative description describing the suggestion group",
         "buttonMappingSuggestions": [
            {
               "id": "my-extension-id",
               "actionProtocol":"cockpit-action",
               "actionName":"Action name",
               "actionId": "my-custom-action-id",
               "button": 0,
               "modifierKey": "regular",
               "description": "A clear description of your action"
            }
         ],
         "targetVehicleTypes": [
            ...
         ],
         "version": ""
      }
   ]
}
```

### WebSocket connection configuration
Extensions can offer a WebSocket connection that sends data to Cockpit. Cockpit asks the user once whether to connect to it.

| Attribute | Type     | Required | Note                                                 |
|-----------|----------|----------|------------------------------------------------------|
| `name`    | `string` | yes      |                                                      |
| `path`    | `string` | yes      | Starts with `/`, relative to the extension's address |

`cockpit_extras.json`
```json
{
   ...
   "webSockets": [
      {
         "name": "Sonar readings",
         "path": "/ws/readings"
      }
   ]
}
```

### Complete cockpit_extras.json example
```json
{
   "targetSystem":"Cockpit",
   "targetCockpitApiVersion":"1.0.0",
   "widgets": [
      {
         "name": "RadCam (192.168.2.191)",
         "iframeUrl": "/?cockpit_mode=true",
         "iconUrl": "/assets/logo.svg",
         "version": "0.2.0-beta.10"
      }
   ],
   "actions": [
      {
         "id": "camera-focus-decrease",
         "name": "Radcam Camera Focus Decrease",
         "type": "http-request",
         "config": {
            "name": "Radcam Camera Focus Decrease",
            "method": "POST",
            "url": "http://{{ vehicle-address }}/extensionv2/radcam/focus",
            "headers": {
               "Content-Type": "application/json"
            },
            "urlParams": {},
            "body": "{\"action\":\"decrease\"}"
         }
      },
      {
         "id": "camera-focus-increase",
         "name": "Radcam Camera Focus Increase",
         "type": "http-request",
         "config": {
            "name": "Radcam Camera Focus Increase",
            "method": "POST",
            "url": "http://{{ vehicle-address }}/extensionv2/radcam/focus",
            "headers": {
               "Content-Type": "application/json"
            },
            "urlParams": {},
            "body": "{\"action\":\"increase\"}"
         }
      },
      {
         "id": "camera-zoom-decrease",
         "name": "Radcam Camera Zoom Decrease",
         "type": "http-request",
         "config": {
            "name": "Radcam Camera Zoom Decrease",
            "method": "POST",
            "url": "http://{{ vehicle-address }}/extensionv2/radcam/zoom",
            "headers": {
               "Content-Type": "application/json"
            },
            "urlParams": {},
            "body": "{\"action\":\"decrease\"}"
         }
      },
      {
         "id": "camera-zoom-increase",
         "name": "Radcam Camera Zoom Increase",
         "type": "http-request",
         "config": {
            "name": "Radcam Camera Zoom Increase",
            "method": "POST",
            "url": "http://{{ vehicle-address }}/extensionv2/radcam/zoom",
            "headers": {
               "Content-Type": "application/json"
            },
            "urlParams": {},
            "body": "{\"action\":\"increase\"}"
         }
      }
   ],
   "joystickSuggestions": [
      {
         "id": "radcam-basic",
         "name": "RadCam basic controls",
         "description": "These controls will allow you to perform basic camera operations",
         "buttonMappingSuggestions": [
            {
               "id": "mock-extension-joystick-focus-decrease",
               "actionProtocol": "cockpit-action",
               "actionId": "camera-focus-decrease",
               "actionName": "Camera Focus Decrease",
               "modifierKey": "regular",
               "button": 6,
               "description": "Decrease the focus of the camera"
            },
            {
               "id": "mock-extension-joystick-focus-increase",
               "actionProtocol": "cockpit-action",
               "actionId": "camera-focus-increase",
               "actionName": "Camera Focus Increase",
               "modifierKey": "regular",
               "button": 7,
               "description": "Increase the focus of the camera"
            },
            {
               "id": "mock-extension-joystick-zoom-decrease",
               "actionProtocol": "cockpit-action",
               "actionId": "camera-zoom-decrease",
               "actionName": "Camera Zoom Decrease",
               "modifierKey": "shift",
               "button": 6,
               "description": "Decrease the zoom of the camera"
            },
            {
               "id": "mock-extension-joystick-zoom-increase",
               "actionProtocol": "cockpit-action",
               "actionId": "camera-zoom-increase",
               "actionName": "Camera Zoom Increase",
               "modifierKey": "shift",
               "button": 7,
               "description": "Increase the zoom of the camera"
            }
         ]
      }
   ]
}
```

## Communicating from an iframe

Pages shown in an iframe widget can talk to Cockpit with `window.parent.postMessage`. Cockpit only handles messages
from the page its widget shows.

### Reading data lake variables
A page can subscribe to any [data lake](@/usage/advanced/index.md#data-lake) variable. Cockpit sends its current value
right away, if it has one, and again on every change. Variables are read-only from an iframe.

```js
window.parent.postMessage({ type: 'cockpit:listenToDatalakeVariables', variable: '/mavlink/1/1/ATTITUDE/roll' }, '*')

window.addEventListener('message', (event) => {
  if (event.data.type === 'cockpit:datalakeVariable' && event.data.variable === '/mavlink/1/1/ATTITUDE/roll') {
    console.log(event.data.value)
  }
})
```

The [`@bluerobotics/cockpit-api`](https://www.npmjs.com/package/@bluerobotics/cockpit-api) package wraps this as
`listenToDatalakeVariable(variable, callback, maxRateHz)`, which also limits how often `callback` runs.

### Points of interest and map overlays
A page can also add points of interest and draw overlays on Cockpit's maps. Ids use lowercase letters, digits and
dashes. Ids are shared by every sender, so prefix them with your extension's name to keep them unique.

| Message `type`                     | Fields                                                                                                    |
|------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `cockpit:addPointOfInterest`       | `poi`: `id`, `name`, `latitude`, `longitude`, and optionally `description`, `heading`, `icon`, `color`    |
| `cockpit:updatePointOfInterest`    | `poi`: `id` and the fields to change. `latitude` and `longitude` go together                              |
| `cockpit:removePointOfInterest`    | `id`                                                                                                      |
| `cockpit:setMapOverlay`            | `overlay`: `id`, `name`, `geojson` (a `FeatureCollection`), and optionally `live`                         |
| `cockpit:appendMapOverlayFeatures` | `id`, `features`                                                                                          |
| `cockpit:clearMapOverlay`          | `id`                                                                                                      |
| `cockpit:setMapGeoTiff`            | `geoTiff`: `id`, `name`, `url`, and optionally `renderMode` (`grayscale`, `intensity` or `bathymetry`)    |
| `cockpit:removeMapOverlay`         | `id`                                                                                                      |

- `icon` is a [Material Design Icons](https://pictogrammers.com/library/mdi/) class, like `mdi-flag`, and `color` a hex code, like `#FF0000`.
- Overlays are styled by their features' [simplestyle](https://github.com/mapbox/simplestyle-spec) properties, and saved on the computer running Cockpit unless `live` is `true`.
- The GeoTIFF's server must allow Cockpit's origin through CORS.

```js
window.parent.postMessage({
  type: 'cockpit:addPointOfInterest',
  poi: { id: 'target-1', name: 'Target 1', latitude: -27.59, longitude: -48.55, icon: 'mdi-flag' },
}, '*')
```

WebSocket connections can send these messages too, as JSON.
