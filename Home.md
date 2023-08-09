
***
Welcome to the Superhack-Taste-Protocol wiki!


TODO by 10 August:
1. Read up on The Graph [Both] - https://ethglobal.com/events/superhack/prizes#the-graph
2. Read up on EAS [Wei Ze] - https://ethglobal.com/events/superhack/prizes#ethereum-attestation-service
3. Research on IPFS (How to write to IPFS) [Zen] - https://docs.ipfs.tech/


# Schema

```mermaid
classDiagram
    Cuisine *-- Ingredient
    Cuisine *-- Step
    Cuisine *-- Image

    Ingredient *-- Image
    
    Step *-- Image

    Cuisine : +String       Name
    Cuisine : +String       Description
    Cuisine : +[]String     Tags
    Cuisine : +[]Ingredient Ingredients
    Cuisine : +[]Step       Steps
    Cuisine : +[]Image      Images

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