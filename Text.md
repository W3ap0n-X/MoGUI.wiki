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
flowchart TD
    A[Text Control]
    AA[Text]
    AB[OnUpdateAction]
    AC[OnEditAction]
    B[Game Variable]


A-->AB
A-->AC
AB-->AA
B-->AB
AA-->AC
AC-->B
```
todo