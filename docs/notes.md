# Project Personal Notes


The project outline states that I work at a real estate company.

I need to make an analysis on crime in the UK.

## Stakeholder wants to know:

- What locations are the most desirable
- What locations are the least desirable

- Any other useful information needed to make decisions around sales

- A general idea of crime across regions
- Two police forces we should study further

### This is for:
- At least 4 police forces
- At least 2 years of data
- Consider crime data/street datasets. Outcome and Stop and Search are optional
    What does this mean?

- EDA should consider:
    - General analysis between regions
    - Distributions regarding crime type
    - Crime map
    - Other analysis perspective you consider relevant
    - Visualizations and analysis



#####################################################################################


### Comments

This seems pretty high level...

Were basically looking at all the forces in the UK and picking some areas which are 'interesting'

    - How are we defining interesting here?


In terms of locations most vs least desirable this means that we need to make some form of ranking

    But rank by what? Im not entirely sure yet.

    - Maybe we can use some ML to create some form of risk index 
        - Logistic regression or PCA to create a crime index
        - Desirable is not actually a label (from what we have so technically this is an unsupervised problem)

" Any other useful information needed to make decisions around sales "

    The immediate thing sticking out to me is finding out if we can forecast crime?
    

    Other data can help here:
        - House prices
        - Demographics
        - Transport proximity
        - Schools

        

### Ideas


    - Use stop and search to see where police suspect crime
        - Find out whether this suspicion is accurate or not
        - Are there areas which are not suspicious but have crime

    - Join the street and outcomes together to see where false reports happen the most, and where true reports happen the most


    Time series on different types of crime by month in a specific force
        violent vs non violent crime
        crime by age groups over time
        

    Map for crime density

    SPATIAL CLUSTERING
    Cluster by crime types in latitude and longitutde 
        also age to see if there are criminal groups
        maybe the same age groups are doing similar crimes

    CLUSTER BY GEOSPATIAL RISK

    We need to make the risk metric

