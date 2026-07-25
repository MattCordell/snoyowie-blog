---
_edit_last: "1"
_oembed_75c98f38394f89c9b351d7bd1a081e3e: '{{unknown}}'
_oembed_01335b1b8b1e64f962d27396c2d93e80: '{{unknown}}'
author: Matt Cordell
categories:
  - terminology
date: "2015-04-29T01:50:18+00:00"
guid: http://snoyowie.com/?p=448
parent_post_id: null
post_id: "448"
tags:
  - description-logic
  - gci
  - terminology
title: Defined Melons
url: /2015/04/defined-melons/

---
Some time back I learnt of a feature of description logic - general concept inclusions (GCI). It took me a while to get my head around the idea, but I found [this post](http://ontogenesis.knowledgeblog.org/1288 "Ontogenesis: Being complex on the left-hand-side...") the most effective, at least for me, in understanding what they were about. The first potential application I saw for these was in supporting the creation of a hierarchy with what I’ll call “vague” classes. This would allow a taxonomy to evolve, by evolving the “definition” – in this case the “left hand side” – of the groupers without interfering with the specific subtypes.

Consider an ontology of fruit. I might define some entities:

```
'Winter melon' EquivalentTo: 'Fruit' and comesFromPlant some 'Benincasa hispida'
```

```
'Honeydew' SubClassOf: 'Fruit' and comesFromPlant some 'Cucumis melo'
```

```
'Cantaloupe' SubClassOf: 'Fruit' and comesFromPlant some 'Cucumis melo'
```

```
'Cherry' SubClassOf: 'Fruit' and comesFromPlant some 'Prunus sp.'
```

```
'Peach' SubClassOf: 'Fruit' and comesFromPlant some 'Prunus persica'
```

Now, let’s say I want to organise these in some sort of groupings, say Melon and Stone Fruit.
Stone fruit is easy, I could say:

```
'Stone fruit' EquivalentTo: 'Fruit' and comesFromPlant some 'Prunus sp.'
```

\*Note that _Prunus persica_ is a linean subtype of the _Genus Prunus_( _Prunus sp._)

But what about my Melon class? I could just go and state subclass relationships for the ones I want. But I’m happy with their definitions, why should I say more? I’m introducing a new concept – that's the one I should be defining. The requirement is that I want it to subsume my existing melons.

The “melons” are spread across a couple of Genus so I can’t use the same approach as used for stone fruit. They’re all from the Cucurbitaceae family, but so are a bunch of other, non-melon, fruit. Enter GCIs.

```
'Fruit' and (hasBiologicalOrigin some 'Benincasa_hispida') SubClassOf 'Melon'
```

```
'Fruit' and (hasBiologicalOrigin some 'Cucumis_melo') SubClassOf 'Melon'
```

After I’ve defined these two GCIs, my three melons above will all classify as subtypes of Melon. I can add more GCIs later if I require more subtypes.

{{< figure align="aligncenter" width=300 src="/wp2015/wp-content/uploads/2015/05/Asserted-GCI.png" alt="Asserted Fruit Taxonomy" caption="Asserted Fruit Taxonomy" >}}

{{< figure align="aligncenter" width=300 src="/wp2015/wp-content/uploads/2015/05/Inferred-GCI.png" alt="Inferred Fruit Taxonomy" caption="Inferred Fruit Taxonomy" >}}

Perhaps I'm misusing GCIs here, but it seems a good way to define these vague things. Although I wonder if it’s almost a backdoor to introducing non-defining properties – which could be abused…

And [here’s](/BlogFiles/Melon_GCIs.owl "Melon GCI.owl") the OWL file.
