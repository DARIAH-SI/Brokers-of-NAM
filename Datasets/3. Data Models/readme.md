For the purpose of illustrating the types of data on which the article will build, this folder contains conceptual schemas corresponding to Data Models (DM) 1 and 2, as discussed in Section Three of the article, as well as preliminary datasets. As these datasets come from our first experiements with the sources and the data, they have been structured differently in each case. The team are currently in the process of unifying this approach, as we set up our relational database tool.

## Contents:

### 1. Folder DM1:

- A visual representation of the conceptual schema of DM1.

- Datasets documenting the political organizations that attended the congresses of the Socialist Party of Chile in the 1950s, based on research in the Chilean and broader Latin American political press. 
 
In this approach, a node file includes all the organizations and shows their participation in different events through the use of attributes. An edges file records connections between parties according to their common attendance to these events.

### 2. Folder DM2:

- A visual representation of the conceptual schema of DM2.
-
- Preliminary data on contacts between the League of Communists of Yugoslavia and the Progressive Socialist Party of Lebanon from 1952 to 1974. These datasets are based on archival research in the Archives of Yugoslavia (Fond 507, League of Communists of Yugoslavia), complemented by information from the Yugoslav newspaper *Borba*. The data is currently in the process of being contrasted and enriched with data coming from the Lebanese political press.

This approach follows a logic more similar to the one of a relational database, first connecting different types of entities through the use of foreign keys, and only later curating files for nodes and edges.

**a. Entities:** Three CSV files corresponding to the entities involved in the contacts: persons, events, and countries. The CSV files are here interrelated through the use of foreign keys. *Note:* Since the data documents bilateral contacts between two organizations based in two different countries, we opted not to create a fourth dataset for organizations. Instead, political affiliation is inferred from the "country" attribute in the persons dataset.

**b. Nodes and edges:** Two CSV files derived from the entity datasets to visualize the data as a two-mode network (persons and events). The edges file records the connections between each person and the events they attended. The network can be subsequently projected as unipartite.
