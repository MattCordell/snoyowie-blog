---
_edit_last: "1"
_jetpack_dont_email_post_to_subs: "1"
_oembed_5556600ac36abbb00e3f58730769200c: '{{unknown}}'
_wpcom_is_markdown: "1"
author: Matt Cordell
categories:
  - quality-assurance
  - terminology
date: "2016-12-13T12:12:24+00:00"
guid: http://snoyowie.com/?p=653
parent_post_id: null
post_id: "653"
summary: The IHTSDO has a preference to define concepts by _[Closest proximal primitive (CPP) parent(s)](https://confluence.ihtsdotools.org/display/DOCEG/7.2.12+Closest+Proximal+Primitive)_. I'm yet to be convinced of the benefit of this approach, and prefer stating any obvious parent (regardless of their definition status) along with a set of defining attributes that are independent of whatever parents are chosen. Upon classification some change in parents might be expected, however the defining attributes should be pretty static. This isn't always the case, and when it happens provides an opportunity to assess and address quality issues within the terminology.
tags:
  - qa
  - snomed-ct
  - terminology
title: A case for not choosing proximal primitives
url: /2016/12/a-case-for-not-choosing-proximal-primitives/

---
The IHTSDO has a preference to define concepts by _[Closest proximal primitive (CPP) parent(s)](https://confluence.ihtsdotools.org/display/DOCEG/7.2.12+Closest+Proximal+Primitive)_. I'm yet to be convinced of the benefit of this approach, and prefer stating any obvious parent (regardless of their definition status) along with a set of defining attributes that are independent of whatever parents are chosen. Upon classification some change in parents might be expected, however the defining attributes should be pretty static. This isn't always the case, and when it happens provides an opportunity to assess and address quality issues within the terminology.

Consider this concept:

{{< figure align="aligncenter" width=596 src="/wp2015/wp-content/uploads/2016/12/6b876c0c-93c5-093e-293f-1c7470b5d9621.png" alt="Stated 50971006\|Repair of aneurysm by suture\|" caption="Stated 50971006\|Repair of aneurysm by suture\|" >}}

The stated relationships seem reasonable enough. But then have a look at the classified state of this same concept:

{{< figure align="aligncenter" width=556 src="/wp2015/wp-content/uploads/2016/12/2af707c9-b279-341a-f015-c043981c69c71.png" alt="DNF 50971006\|Repair of aneurysm by suture\|" caption="DNF 50971006\|Repair of aneurysm by suture\|" >}}

The introduction of a second role group seems unnecessary, a _Closure_ is a type of _Repair_. The main difference is the introduction of the _Procedure Site = Structure of cardiovascular system_ attribute, inherited from the parent concept

{{< figure align="aligncenter" width=438 src="/wp2015/wp-content/uploads/2016/12/5ccf8461-1ae1-f6e2-9927-b5a1000708c81.png" alt="75087007\|Repair of aneurysm (procedure)\|" caption="75087007\|Repair of aneurysm (procedure)\|" >}}

This raises the issue:

> If a _CPP_ modelling approach was adopted here (it wasn't) and the upper level _Procedure (procedure)_ was chosen as the parent. The _Repair of aneurysm by suture_ would not not classify as a type of _Repair of aneurysm._

Obviously not correct. So,

1. Should we include this attribute on our original definition or _Repair of aneurysm by suture_?
1. Should the procedure site be removed from _Repair of aneurysm_?

Either way, by NOT employing the _CPP_ approach here, has revealed an opportunity to improve the terminology. And if it were adopted, a significant lineage would be missing.
