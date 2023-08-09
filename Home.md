
***
Welcome to the Superhack-Taste-Protocol wiki!


TODO by 10 August:
1. Read up on The Graph [Both] - https://ethglobal.com/events/superhack/prizes#the-graph
2. Read up on EAS [Wei Ze] - https://ethglobal.com/events/superhack/prizes#ethereum-attestation-service
3. Research on IPFS (How to write to IPFS) [Zen] - https://docs.ipfs.tech/


# Schema

```mermaid
classDiagram
    Food *-- Ingredient
    Food *-- Step
    Food *-- Image

    Ingredient *-- Image
    
    Step *-- Image

    Food : +String       Name
    Food : +String       Description
    Food : +[]String     Tags
    Food : +[]Ingredient Ingredients
    Food : +[]Step       Steps
    Food : +[]Image      Images

    Ingredient : +String  Name
    Ingredient : +String  Description
    Ingredient : +[]Image Images


    Step : +String  Title
    Step : +String  Description
    Step : +[]Image Images

    Image : +String Title
    Image : +String Description
    Image : +String Link
```