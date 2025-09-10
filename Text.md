Text controls are used to display text. 
Text can either be static text or a bound variable

# Properties
## Value
The string being displayed within the text control

## TxtElement
Used to select typography preset. 

## Settings
Used to control the font/typography settings for this specific text cotnrol


# Usage
```mermaid
%%{init: {
  "theme": "neutral",
  "flowchart": {
    "defaultRenderer": "elk"
  },
  "elk": {
    "mergeEdges": false,
    "nodePlacementStrategy": "NETWORK_SIMPLEX"
  }, "layout" : "elk"

}}%%
flowchart LR

        Start --> Decision
        Decision -- Yes --> Continue --> Start
        Decision -- No --> Stop

```
```mermaid
flowchart LR
        Start --> Decision
        Decision -- Yes --> Continue --> Start
        Decision -- No --> Stop

```
```mermaid
info
```
todo