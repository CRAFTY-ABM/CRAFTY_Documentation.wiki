Overview
---
Competitiveness is designed to capture the idea of the value which society places on an agent's output. As such, it could be seen as equivalent to money or utility. In general, it is based on demand and supply (or residual demand) and productivity, but the way this is managed can have strong implications for model behaviour. 

<img src="https://render.githubusercontent.com/render/math?math=\Large Residual Demand= Demand - Supply"/> 


As demand can be modelled at
[Region](Region) and [Cell](Cell) levels, so can competitiveness be calculated.

Computation
---
![240128830](https://user-images.githubusercontent.com/46784068/94438684-bb602400-019f-11eb-876c-13d80f4d2df4.png)

 
Current implementations are:

-   [SimpleCompetitivenessModel](SimpleCompetitivenessModel):
    this is essentially the dot product of production and residual
    demand, with a couple of optional tweaks.
-   [CurveCompetitivenessModel](CurveCompetitivenessModel):
    a more complex model of competitiveness allowing the applications of
    functions.
 