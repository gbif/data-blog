---
title: Good SAMaritans – Modelling and sharing samples and specimens collected during Survey and Monitoring (SAM) events
date: '2026-12-10'
slug: sam-material
categories:
  - GBIF
tags:
  - SAM
  - Humboldt
  - DwC-DP
  - Darwin Core
  - DwC-A
  - publish
  - material
  - sample
  - DNA
  - digitisation
lastmod: '2026-09-07'
keywords: ['Survey And Monitoring', 'Humboldt Extension', 'Data modelling']
description: ''
comment: no
toc: ''
autoCollapseToc: no
postMetaInFooter: no
hiddenFromHomePage: yes
draft: yes
contentCopyright: no
reward: no
mathjax: no
mathjaxEnableSingleDollar: no
mathjaxEnableAutoNumber: no
hideHeaderAndFooter: no
flowchartDiagrams:
  enable: no
  options: ''
sequenceDiagrams:
  enable: no
  options: ''
---

Welcome friends to the Good SAMaritans series where you (and I) learn how to format and share Survey and Monitoring (SAM) data to GBIF.

And to do so, we have the best accomplices! [Kate Ingenloff](https://orcid.org/0000-0001-5942-9053), our SAM data mapping expert and Sam the Secretary bird, our – now world famous – SAM mascot.

Together, we were [introduced to SAM data](https://data-blog.gbif.org/post/sam-introduction/), taught [how to model survey targets](https://data-blog.gbif.org/post/sam-survey-scope/), worked on [space and time](https://data-blog.gbif.org/post/sam-survey-where-when/), learnt [how to report survey protocols](https://data-blog.gbif.org/post/sam-survey-protocol/) and [how to model efforts](https://data-blog.gbif.org/post/sam-survey-effort/) in surveys and monitoring events.

> NB: This series is meant to be lightweight and fun to provide an introduction to SAM topics. For comprehensive approach, please check out [Kate’s excellent guide](https://docs.gbif.org/guide-publishing-survey-data/en/) (note that the guide has recently been updated and now contains very detailed examples).

At the time of this post, it is December and where I live, in Denmark. Many people temporarily migrate south where sun still exists (or so I have heard). For the rest of us stuck here, there are always [gløgg](https://en.wikipedia.org/wiki/Glögg), [ableskiver](https://en.wikipedia.org/wiki/Æbleskiver) and Christmas celebrations.

And for the festive occasion, here is [a little present](https://doi.org/10.35035/sam-comic) for you. My colleague Javier helped me turn the first SAM blogpost into a printable comic. I even made a Marie character to narrate the story. Javier wrote instructions on how to print and assemble the comic yourself. I hope you enjoy it. Let me know if you print it!

Now, for today’s topic: material samples and specimens!

<img align="center" src="/post/2026-12-10-sam-material/sam_jule_presents.png" alt="Sam discovered presents under the tree">

Not all surveys aim to collect physical material. Many protocols rely on sightings, recordings or catch and release to determine the presence and identity of a given species.

If this is the case for your survey, all you have to do is specify that no material sample was collected and call it a day.

For people who are collecting materials, you need to think about:

* The type of material collected
* Who collected the material
* Who is responsible for the material after collection
* Whether this material is stored and accessioned in an institution (for example specimens in a museum)
* Whether the material is digitized
* Whether the material is sequenced
* The relationships between different materials and between material and measurements

<img align="center" src="/post/2026-12-10-sam-material/Sam-confused.png" alt="Sam is confused" width="300"/>

Let’s imagine for a moment that you are an adventurer. And your quest is to format and share complete data about the material you collected.

Along the way, you might have to make a few detours and complete side quests. For example, if your material is sequenced, we have a whole set of recommendations on how to share the sequence-related information on GBIF.

Instead of putting all the modelling at the end as I have done previously, I will go through each aspect as I introduce the various “side quests” of data modelling. Don’t forget to check the summary at the end!

<img align="center" src="/post/2026-12-10-sam-material/No-sample.png" alt="No material collected" width="300"/>

## If no material was collected

In the Darwin Core Archive (**DwC-A**) model, when no material is collected, you can use the **Humbolt extension** field [hasMaterialSamples](https://rs.tdwg.org/eco/terms/hasMaterialSamples) = False. See [this part](https://docs.gbif.org/guide-publishing-survey-data/en/#material-samples) of Kate’s guide. And here is an example below.

<img align="center" src="/post/2026-12-10-sam-material/no-material-DwC-A.png" alt="Modelling no sample collected in DwC-A">

In the Darwin Core Data Package (**DwC-DP**) model, you can use the same field ([hasMaterialSamples](https://dwc.tdwg.org/dwc-dp/qrg/#Survey__hasMaterialSamples) = False) in the **Survey** table.
See this example:

<img align="center" src="/post/2026-12-10-sam-material/no-material-DwC-DP.png" alt="Modelling no sample collected in DwC-DP">

Then you have completed your quest! (At least when it comes to modelling data about material).

<img align="center" src="/post/2026-12-10-sam-material/bycatch.png" alt="Sam collected material (sometimes it is bycatch)" width="300"/>

## If material was collected

You need to set [hasMaterialSamples](https://rs.tdwg.org/eco/terms/hasMaterialSamples) = True in **Humboldt extension** in **DwC-A**.

Please use [materialEntityType](https://dwc.tdwg.org/list/#dwc_materialEntityType) to specify the type of material collected in the **Humboldt extension** in **DwC-A**. The types of samples could describe whole specimens, environmental samples, feathers, etc. There is currently no controlled vocabulary for this field.

Don’t forget to document who collected the samples (see [our blogpost on protocols](https://data-blog.gbif.org/post/sam-survey-protocol/) for more information).

Note that the fields have the same names in the **survey** table in **DwC-DP**.


