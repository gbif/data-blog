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

<img align="center" src="/post/2026-12-10-sam-material/Vouchered-sample.png" alt="Vouchered sample" width="300"/>

## If the material collected is stored and accessible to others

This side quest can also be called the Voucher Quest!

If the material you collected wasn’t discarded right away and others may be able to access it, you need to spread the word. Even if none of the samples have been digitized.

In the **DwC-A** model, you can do so in the **Humboltd Extension** by using [hasVouchers](https://rs.tdwg.org/eco/terms/hasVouchers) = `True` and sharing the acronym of the hosting institution in the [voucherInstitutions](https://rs.tdwg.org/eco/terms/voucherInstitutions) field.

The same fields are available in the **survey** table in the **DwC-D**P model.

Note that if the samples have individual digital records, you can give even more information, see the next quest for more information.

    <img align="center" src="/post/2026-12-10-sam-material/grscicoll.png" alt="Global Registry of Scientific Collections logo" width="300"/>
    
> Perhaps some of you already know this but I am responsible for coordinating the [Global Registry of Scientific Collections](https://scientific-collections.gbif.org/) (GRSciColl) which aims to document physical scientific collections around the world.
> 
> I won’t go in the details here (because there is so much more to talk about) but if you have samples stored somewhere in a collection, please document it GRSciColl. If you need help, you can write to scientific-collections@gbif.org. I will be very happy to assist


<img align="center" src="/post/2026-12-10-sam-material/Digitized-sample.png" alt="Digitised sample" width="300"/>

## If your material is digitized

I shall name this side quest the Occurrence quest!

If you can document when and where your sample was collected as well as the taxon that the sample is evidence for, this is a quest for you.

Making occurrences will be its own separate blog post so I won’t go in the details here. But there are a few things you need to keep in mind.

* If you would like to use the **DwC-DP** model, you don’t technically need to make occurrences, you can use the **material** table only.
    * However, I strongly advise you **make occurrences anyway** so the data can be displayed in GBIF maps and dashboards.
* Whether you use **DwC-A** or **DwC-DP**, you will need to define the type of material for each record:
    * In **DwC-A** this means using the [basisOfRecord](https://dwc.tdwg.org/terms/#dwc:basisOfRecord_ field in the occurrence table.
    * In **DwC-DP** you should use the fields [materialEntityCategory](https://dwc.tdwg.org/dwc-dp/qrg/#Material__materialEntityCategory) and [materialEntityType](https://dwc.tdwg.org/dwc-dp/qrg/#Material__materialEntityCategory) in the **material** table.
* You can specify where the specimen is located using the collection and institution code and identifier fields in the **occurrence** table for **DwC-A** and in the **material** table for **DwC-DP**. Don’t forget to make sure the collections and institution referenced are described on [GRSciColl](https://scientific-collections.gbif.org/).

<img align="center" src="/post/2026-12-10-sam-material/Derived-data.png" alt="Derived data" width="300"/>

## If your material is associated with additional data

This is what I decided to call the Relationship quest!

Because you will have to model the relationship between the material and these measurements as well the relationships between different pieces of material when needed.

In **DwC-A**, assuming that you have made occurrences for your material, you can use the **measurmentOrFacts** extension to capture measurements associated with your samples.

In **DwC-DP**, if you created a material table, such data can be modelled with the [materialAssertion](https://dwc.tdwg.org/dwc-dp/qrg/#Material%20Assertion) table.


In the case where you need to model the relationship between two pieces of materials (for example a skull and a tissue sample of the same specimen):

* You can use the **resourceRelationship** **extension** in **DwC-A**.
* You can use the field [isPartOfMaterialEntityID](https://dwc.tdwg.org/dwc-dp/qrg/#Material__isPartOfMaterialEntityID) in the **material** table of the **DwC-DP**.


<img align="center" src="/post/2026-12-10-sam-material/Sequenced-sample.png" alt="Sequenced sample" width="300"/>

## If your material was sequenced

I call this one, the DNA quest! It is a somewhat longer quest. If you are interested, you can read the GBIF guide on the topic:

> Abarenkov K, Andersson AF, Bissett A, Finstad AG, Fossøy F, Grosjean M, Hope M, Jeppesen TS, Kõljalg U, Lundin D, Nilsson RN, Prager M, Provoost P, Schigel D, Suominen S, Svenningsen C & Frøslev TG (2023) Publishing DNA-derived data through biodiversity data platforms, v1.4. Copenhagen: GBIF Secretariat. https://doi.org/10.35035/doc-vf1a-nr22.

And if you ever want to see a series of goofy blogpost on formatting and publishing DNA-related data, please leave a comment.

<img align="center" src="/post/2026-12-10-sam-material/Secretary_Bird.png" alt="Sam catching butterflies things" width="300"/>

## Sam data example

If you have been following our posts, you know that Sam the secretary bird has been surveying two species of butterflies on Survey Island. The specimens for the target species as well as the bycatches were all vouchered and sent to the entomological collection of Sam’s university. Sam was able to digitize the specimens, but they weren’t sequenced.

Usually, I summarize the elements of theses posts in a printable cheat sheet. But today I decided to create [a printable maze](https://gbif.box.com/s/8pgepvjlwnob6639qllml8iijeqhpznu) instead.

In French we have a saying for when someone is overthinking something: *“Tu t’en fais toute une montagne!”* (roughly translated as “you are making a mountain out of it”). So, I made a mountain out of modelling material data. You are welcome.

(Note that the same saying exists about making cheese instead of a mountain, I thought non-French people could relate more to climbing mountains).

Each orange arrow shows you the path you need to take depending on how your material was handled. Each yellow flag represents a different aspect of modelling material data.

Here is Sam’s version.

<img align="center" src="/post/2026-12-10-sam-material/The-material-data-quest-sam.png" alt="Sam's mountain maze"/>

Here is the example we have with Sam data modelled by Kate in DwC-A and DwC-DP.

In DwC-A:

<img align="center" src="/post/2026-12-10-sam-material/Sam-material-DwC-A.png" alt="Material DwC-A"/>

See it bigger [here](https://github.com/gbif/data-blog/blob/master/content/post/2026-12-10-sam-material/Sam-material-DwC-A.png).

In DwC-DP:

<img align="center" src="/post/2026-12-10-sam-material/Sam-material-DwC-DP-part1.png" alt="Material DwC-DP"/>

See it bigger [here](https://github.com/gbif/data-blog/blob/master/content/post/2026-12-10-sam-material/Sam-material-DwC-DP-part1.png).

Here is how to connect occurrences to material and event in DwC-DP:

<img align="center" src="/post/2026-12-10-sam-material/Sam-material-DwC-DP-part2.png" alt="Material DwC-DP connected to occurrences"/>

See it bigger [here](https://github.com/gbif/data-blog/blob/master/content/post/2026-12-10-sam-material/Sam-material-DwC-DP-part2.png).

In the next post, we will talk about making occurrences!

But before you leave, here is another little bonus, Sam finding an Owly sulphur (Libelloides coccajus) as a thank you to Sophie from our French node who recently won [our 2026 quiz](https://vimeo.com/1252656052). Sophie, thank you so much for your support to the community!

<img align="center" src="/post/2026-12-10-sam-material/Owly-sulphur.png" alt="Sam and the Owly sulphur" width="450"/>

This blogpost was produced as part of the **BEAGLE Project**, with funding from European Union’s Horizon Europe Research and Innovation Programme - ID No 101288886


<img align="center" src="/post/2026-12-10-sam-material/beagle_logo.png" alt="Beagle logo" width="200"/>

<img align="center" src="/post/2026-12-10-sam-material/EN V Funded by the EU_POS.jpg" alt="EU flag" width="200"/>







