---
_edit_last: "1"
_wp_old_date: "2018-04-09"
_wpcom_is_markdown: "1"
author: Matt Cordell
categories:
  - terminology
  - uncategorised
date: "2018-04-03T11:00:45+00:00"
guid: http://snoyowie.com/?p=806
parent_post_id: null
post_id: "806"
tags:
  - snomed-ct
  - substance
title: Beer is not ethanol
url: /2018/04/beer-is-not-ethanol/

---
Recently I was shown this curious subhierarchy in SNOMED CT![](/wp2015/wp-content/uploads/2018/04/Beer-IS-Ethanol.png) **Beer IS A Ethanol**?

My first response was that these things are mixtures. And as such should have a _contains_ or _has ingredient_ type of relationship. _Beer contains ethanol_.

Which then raises the idea that these things are products. (There **is** such a thing as non-medicinal products!) But not all _mixtures_ are products.

In fact, almost everything that isn't a pure chemical is a mixture to some degree. And whilst I don't think we need to define the composition of all substances. We should be mindful of the difference between subclasses and constituents. [![](/wp2015/wp-content/uploads/2018/04/milk.png)](/wp2015/wp-content/uploads/2018/04/milk.png)

So _Milk protein_ is a subclass; if _Milk (substance)_ means "any substance in milk". But that's not likely.Also, see [Chocolate milk](http://ontoserver.csiro.au/shrimp/?concept=46329000&system=http://snomed.info/sct&versionId=http://snomed.info/sct/32506021000036107/version/20180331).

Here is where our [definition of a substance](https://confluence.ihtsdotools.org/display/IAP/5.+Definition+of+Substance+in+SNOMED+CT) in SNOMED CT is helpful.

> ...we allow substance class distinctions that accept or reject an instance based on whether the instance has a sufficient proportion of constituent(s) to fulfill a role...

There are properties of ethanol that are not inherent in beer. For example, being flammable. So it's not a subtype.

So what about a [high alcohol spirit](https://en.wikipedia.org/wiki/Bacardi_151)?

That depends, but [looking further up the hierarchy](http://ontoserver.csiro.au/shrimp/?concept=53410008&system=http://snomed.info/sct&versionId=http://snomed.info/sct/32506021000036107/version/20180331) is helpful. We've got ancestors _Chemical_ and _Organic compound_. While valid for ethanol, alcoholic drinks are neither of these things.

Similarly for milk. I'd be inclined to say _chocolate milk_ is a type of _milk_. It's got all the same properties, plus milk and sugar! There's a risk an ancestor could be introduced later that invalidates my claim. But for the most part, I think it's reasonable.

The other rule of thumb is specific chemicals (compounds and elements) generally shouldn't have subtypes. With the exception of isomers and isotopes etc.

So should "Products" be subclasses of substances? I think the answer is sometimes...
