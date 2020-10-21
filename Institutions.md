Institutions can be regional or global and are assigned a behavioural type (see Table 1) that is responsible for their complex decision making on actions they perform (see section 2. Individual Decision Making, Institutions).

At each modelled time step, institutional agents perceive the land use system and possibly trigger decision making as defined. Then, the level of service production achieved by an agent is given a benefit value via a benefit function that relates production levels to unmet demand. Agents compete for land based on these benefit values, and this com- petition is affected by individual or typological behaviour. Table 3 gives an overview of the CRAFTY SIRIOS simulation schedule.

All of the institutional agents then have a chance to update their policies if the desired land use effects have not occurred (according to user-defined criteria related to the above updates), in particular their effects on benefit values.


Institutional decision making is inspired by the Theory of Planned Behaviour (TPB; Ajzen1991) to capture various in- fluences on their decision making and also maintain analytical tractability in terms of tracing back their decisions. Table 5 lists central assumptions regarding the representation of institutions.



Design assumptions made in CRAFTY SIRIOS for the modelling of institution agents.
-------------------------------------

CRAFTY models two separate kinds of decision making, namely land use behaviour of land managers on the micro level and decisions about subsidising by institutional agents on two levels (regional and global).

- Institutional agents have a fixed set of potential actions.

The set of potential actions an agent may select in decision making processes and perform afterwards needs to be defined and assigned beforehand. However, the usefulness of potential actions towards preferences changes.

The evolution of potential actions during the time span of simulation can be emu- lated by defining them beforehand and let their utility become positive not before a certain time step.


- Institutions can act by adjusting benefit values (i.e. provid- ing subsidies or disincentives).

Institutions can adapt their actions by choosing between their potential actions in response to their preferences for judging the success or failure of intervention (monitoring actions’ effects).

Numerous examples of institutions acting in these ways are available (see e.g. Huang, Wang, Zhi, Huang, & Rozelle (2011), Skinner, Kuhn, & Joseph (2001) and Swinnen & Gow (1999)), and we contend that these are sufficient for a stylised description of institutional behaviour.


Land managers pursue a satisficing approach in their behaviour. They perceive their production and become aware of the benefit it means to them. Depending on the relation of this benefit to their individual giving up and giving in thresholds (see above) they continue, may give in to another type of land use or simply abandon their land. Figure 3 illustrates the decision making model according to (Schluter2017). Spatial conditions impact on land manager’s deci- sion making as they influence their performance. Therefore, land use is adapted to service demands and changing conditions, e.g. due to climate change.

Institutional Agents pursue the objective of closing the demand supply gap within the area they are responsible
for. These institutions can adjust agent benefits, which is equivalent to the provision of incentives (e.g., subsidies) for certain services (production-based). These adjustments may consider specific functional roles, so particular areas and/or land managers can be targeted for incentivisation. First, decisions are triggered in case the gap between de- mand and supply as perceived by an institution exceeds the institution’s threshold. The institutional agent then ap- plies deliberative decision making inspired by the Theory of Planned Behaviour (Ajzen1991) as shown in Figure 4. Potential behavioural options, i.e. ways to subsidise particular land managers, are assessed in terms of costs (part of institutions’ attitude), social approval (representing social norm), and their potential to close the demand supply gap (perceived behavioural control). The values are weighted by the agent’s preferences (e.g., strong preference to achieve balance between demand and supply of a certain service), and the best scoring action is performed after- wards. Modelled institutions do not adapt their behaviour via changing their behavioural options but the current context has an impact on the evaluation of these options.


The decision making submodel is realised by the integration of the Lightweight Architecture for boundedly Rational Agents (LARA)3 (Briegel et al., 2012). as depicted in Figure 5.

Several institutions may be active in a region or globally, and they have cumulative effects on benefit values. For
instance, taking Iben to be the overall effect on benefits, an agent’s effective benefit value is: 𝑈􏰀,􏰁 =􏰂𝐼􏰃􏰄􏰅,􏰁(𝑓􏰀,􏰆(𝐼􏰇􏰀􏰈,􏰁(𝐶􏰁))𝑢(𝑟􏰆))
􏰉
Institutional agents adapt their subsidising behaviour to changes in service demand, which is expressed in different demand supply gaps.


-   [Setup](#Institutions-Setup)
-   [Implementations of
    Institutions](#Institutions-ImplementationsofInstitutions)
    -   [DefaultInstitution](#Institutions-DefaultInstitution)
    -   [InnovativeInstitution](#Institutions-InnovativeInstitution)
    -   [RepeatingInnovativeInstitution](#Institutions-RepeatingInnovativeInstitution)
    -   [CapitalDynamicsInstitution](#Institutions-CapitalDynamicsInstitutionCapitalDynamicsInstitution)
-   [Implementations of
    InstitutionTargetRecruitment Components](#Institutions-ImplementationsofInstitutionTargetRecruitmentComponents)
    -   [ProbabilityRandomRecruitment](#Institutions-ProbabilityRandomRecruitment)
    -   [NumberRandomRecruitment](#Institutions-NumberRandomRecruitment)
    -   [RepetitiveRecruitment](#Institutions-RepetitiveRecruitment)



Each Region has a set of Institutions, whose effects are combined.
Institutions can have any internal structure, but there are a number of
subclasses with distinctive functionality.

Setup {#Institutions-Setup}
=====

Institutions are included in Region files, either as `institutions`
(i.e. inline) or as `institutionFile` (references to a file containing
an institution).

 
```xml
<region ...
    <institution class=" classname " ... >
    </institution>
    <institutionFile>filename</institutionFile>
...
</region>
```
 

In the instituionFile it is possible to define a single institution
(element `institution`) or multiple institutions enclosed in an
`institutionsList` element:

```xml
<institutionsList>
    <institution class="org.volante.abm.social.InnovativeInstitution">
        <innovation class="org.volante.abm.example.socialInteraction.ProductivityInnovation" id="CropProductivityInnovation">
            <affectedServices>Cereal</affectedServices>
        </innovation>
        <targetRecruitmentComp class="org.volante.abm.institutions.recruit.ProbabilityRandomRecruitment">
            <probability>0.05</probability>
        </targetRecruitmentComp>
    </institution>
    <institution class="org.volante.abm.social.InnovativeInstitution">
        <innovation class="org.volante.abm.example.socialInteraction.ProductivityInnovation" id="CropProductivityInnovation">
            <affectedServices>Meat</affectedServices>
        </innovation>
        <targetRecruitmentComp class="org.volante.abm.institutions.recruit.ProbabilityRandomRecruitment">
            <probability>0.1</probability>
        </targetRecruitmentComp>
    </institution>    
</institutionsList>
```  

Implementations of Institutions {#Institutions-ImplementationsofInstitutions}
===============================

DefaultInstitution {#Institutions-DefaultInstitution}
------------------

There are three methods to override to do useful things with
institutions:

 
```java
public double adjustCompetitiveness( PotentialAgent agent, Cell location, UnmodifiableNumberMap<Service> provision, double competitiveness )
``` 

This allows the institution to adjust the competitiveness of either service provision or certain agents, can be done spatially by using the location.

```java
public void adjustCapitals( Cell c )
```

Used to adjust the capital levels present in a given cell.

```java
public boolean isAllowed( PotentialAgent agent, Cell location )
```

Used to forbid agents from being in certain locations

The DefaultInstitution provides a way to give subsidies to agents, or
for services, and to add/subtract capital levels. This may not be useful
on its own, but it should be a useful starting point for defining more
detailed functionality.

InnovativeInstitution {#Institutions-InnovativeInstitution}
---------------------

This innovation is capable of triggering innovations at certain ticks.

::: {.table-wrap}
  Parameter               Type                           Default   Required   Description
  ----------------------- ------------------------------ --------- ---------- -----------------------------------------------------------
  innovation              Innovation                     null      yes        Innovation to trigger. Needs to be specified inline.
  targetRecruitmentComp   InstitutionTargetRecruitment   null      yes        Component responsible for recruitment of informed agents.
  innovationReleaseTick   int                            0         no         Tick of release
:::

```xml
<institution class="org.volante.abm.social.InnovativeInstitution">
   <innovation class="org.volante.abm.example.socialInteraction.ProductivityInnovation" id="CropProductivityInnovation">
        <affectiveAFTs>C_Cereal, NC_Cereal</affectiveAFTs>
        <affectedAFTs>C_Cereal, NC_Cereal</affectedAFTs>        
        <affectedServices>Cereal</affectedServices>
        <adoptionFactor>1.0</adoptionFactor>
    
        <neighbourThresholds aft="C_Cereal">0.5</neighbourThresholds>
        <neighbourThresholds aft="NC_Cereal">0.8</neighbourThresholds>
        <normaliseProductivity>true</normaliseProductivity>
    </innovation>
    <targetRecruitmentComp class="org.volante.abm.institutions.recruit.ProbabilityRandomRecruitment">
        <probability>0.05</probability>
    </targetRecruitmentComp>
    <innovationReleaseTick>2012</innovationReleaseTick>
</institution>
```

RepeatingInnovativeInstitution {#Institutions-RepeatingInnovativeInstitution}
------------------------------

`RepeatingInnovativeInstitution`s implement the `PreTickAction`
interface to renew `RepeatingInnovation`s according to their renewal
interval: they request the renewed innovation and spread it.

For information about the innovation framework and setting up
innovations see [Insititutions and Innovations](Insititutions-and-Innovations).

[]{#Institutions-CapitalDynamicsInstitution .confluence-anchor-link}CapitalDynamicsInstitution {#Institutions-CapitalDynamicsInstitutionCapitalDynamicsInstitution}
----------------------------------------------------------------------------------------------

This institutions allows time-dynamic adaptations to capital levels.
Factors for adaptations are stored in a CSV file. See [Adjusting
Capitals](Adjusting-Capitals_246910770.html) for more information on the
topic.

::: {.table-wrap}
  Parameter               Type     Default   Description
  ----------------------- -------- --------- --------------------------------------------------------
  captialAdjustmentsCSV   String   null      CSV filename that points to capital adaptation factors
  tickCol                 String   Year      Column name of tick column
:::

Configuration example:

**Institution\_DynamicCapitals.xml**

```xml
<institution class="org.volante.abm.institutions.CapitalDynamicsInstitution">
    <captialAdjustmentsCSV>csv/CapitalAdaptationFactors.csv</captialAdjustmentsCSV>
    <tickCol>Year</tickCol>
</institution>
```

Implementations of InstitutionTargetRecruitment Components {#Institutions-ImplementationsofInstitutionTargetRecruitmentComponents}
==========================================================

InstitutionTargetRecruitment components are responsible for selecting
the initial set of agents the innovation is passed to.

ProbabilityRandomRecruitment {#Institutions-ProbabilityRandomRecruitment}
----------------------------

Recruits each agent from the passed set with probability given by `probability`.

::: {.table-wrap}
  Parameter              Type     Default   Required   Description
  ---------------------- -------- --------- ---------- -----------------------------------------------------------------------------------------------
  initialAwarenessProb   double   0.05      no         Probability of an agent to become initially aware. This is alternative to numInitialAdopters!
:::

NumberRandomRecruitment {#Institutions-NumberRandomRecruitment}
-----------------------

Randomly recruits the number given as `number` from the passed set of
agents.

::: {.table-wrap}
  Parameter            Type     Default   Required   Description
  -------------------- -------- --------- ---------- ----------------------------------------------
  numInitialAdopters   double   0         no         Number of agents that is selected at random.
:::

RepetitiveRecruitment {#Institutions-RepetitiveRecruitment}
---------------------

Asks the `initialTargetRecruitment` for the first set of target
recruitment agents and returns that for every subsequent requests.

::: {.table-wrap}
  Parameter                  Type                           Default                   Required   Description
  -------------------------- ------------------------------ ------------------------- ---------- ----------------------------------------------------------------------------------------------------------
  initialTargetRecruitment   InstitutionTargetRecruitment   \-                        yes        Applied to determine the first set of target recruitment agents
  additionalRecruitment      InstitutionTargetRecruitment   NumberRandomRecruitment   no         Applied to retrieve additional agents in case agents have been removed from the initial set in meantime.
 