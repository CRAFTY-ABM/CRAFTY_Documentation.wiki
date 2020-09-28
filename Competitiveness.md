Created by [ Dave Murray-Rust]{.author}, last modified by [ Sascha
Holzhauer]{.editor} on Oct 21, 2014

Overview {#Competitiveness-Overview}
========

Competitiveness is designed to capture the idea of the value which
society places on an agent\'s output. As such, it could be seen as
equivalent to money or utility. In general, it is based on demand and
supply (or residual demand) and productivity, but the way this is
managed can have strong implications for model behaviour

As demand can be modelled at
[Region](/pages/createpage.action?spaceKey=CRAFTY&title=Region&linkCreation=true&fromPageId=189500943){.createlink}al
and
[Cell](/pages/createpage.action?spaceKey=CRAFTY&title=Cell&linkCreation=true&fromPageId=189500943){.createlink}
levels, so can competitiveness be calculated.

Computation {#Competitiveness-Computation}
===========

[![](attachments/189500943/240128830.png){.confluence-embedded-image}]{.confluence-embedded-file-wrapper}

Implementations {#Competitiveness-Implementations}
===============

Current implementations are:

-   [SimpleCompetitivenessModel](SimpleCompetitivenessModel_189500938.html):
    this is essentially the dot product of production and residual
    demand, with a couple of optional tweaks.
-   [CurveCompetitivenessModel](CurveCompetitivenessModel_223984147.html):
    a more complex model of competitiveness allowing the applications of
    functions.
 