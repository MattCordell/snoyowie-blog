---
_edit_last: "1"
_wp_old_date: "2018-04-24"
_wpcom_is_markdown: "1"
author: Matt Cordell
categories:
  - terminology
date: "2018-04-08T11:00:19+00:00"
guid: http://snoyowie.com/?p=838
parent_post_id: null
post_id: "838"
summary: An off the shelf terminology solution can save developers a lot of time. However, depending on the feature set offered, you can lose a lot of the capabilities provided by SNOMED CT. Especially so with a FHIR server, whose standardised API supports text searching and subsumption, but little else in the way of queries leveraging the terminology concept model. Until ECL…
tags:
  - ecl
  - fhir
  - implementation
  - ontoserver
  - snomed-ct
  - terminology
title: Constraining SNOMED CT with ECL
url: /2018/04/constraining-snomed-ct-with-ecl/

---
An off the shelf terminology solution can save developers a lot of time. However, depending on the feature set offered, you can lose a lot of the capabilities provided by SNOMED CT. Especially so with a FHIR server, whose standardised API supports text searching and subsumption, but little else in the way of queries leveraging the terminology concept model. Until ECL…

During last years SNOMED CT expo I tweeted that [ECL](https://confluence.ihtsdotools.org/display/DOCECL) is [going to be a game changer](https://twitter.com/Matt_Cordell/status/921307987356024832) for SNOMED CT. In my opinion, the two main implementation use cases for ECL are:

- Defining implicit value sets;
- A dedicated query language for secondary analysis of health records.

Ontoserver allows implementers to define implicit value sets for use at runtime, which is especially useful for constraining search fields. Of course, you can use any reference sets that might be available (depending on which edition you're using) and most often these bundled refsets are probably adequate. But sometimes you might want a more precise constraint. Or you simply don't want to be dependent on the refsets.

Let's say we have two fields, "Presenting problem" and "Diagnosis".

The most straightforward approach is to constrain both fields just to use concepts from the clinical finding hierarchy. But where's the fun in that?

Let's say we want the diagnosis field constrained to things somehow relevant to the presenting problem. For now, I'm going to say that a shared _finding site_ will determine the "relevance".

So let's say [_Injury of forearm_](http://ontoserver.csiro.au/shrimp/?concept=125597008&system=http://snomed.info/sct&versionId=http://snomed.info/sct/32506021000036107/version/20180430) is entered as the presenting problem. We can determine all the specific body structure candidates that may have been injured using a query such as:

```
<< (125597008 | Injury of forearm | . 363698007 |Finding site|)

```

The diagnosis field can then be constrained to just the Clinical finding for these structures.

[<< 404684003 \| Clinical finding \| : 363698007 \|Finding site\| =](http://ontoserver.csiro.au/shrimp/ecl.html?q=%3C%3C%20404684003%20|%20Clinical%20finding%20|%20:%20363698007%20|Finding%20site|%20=%20%3C%3C%20(125597008%20|%20Injury%20of%20forearm%20|%20.%20363698007%20|Finding%20site|)) [<< (125597008 \| Injury of forearm \| . 363698007 \|Finding site\|)](http://ontoserver.csiro.au/shrimp/ecl.html?q=%3C%3C%20404684003%20|%20Clinical%20finding%20|%20:%20363698007%20|Finding%20site|%20=%20%3C%3C%20(125597008%20|%20Injury%20of%20forearm%20|%20.%20363698007%20|Finding%20site|))

Now the Diagnosis field is limited to around 500 concepts, compared to over 100 thousand with the entire Clinical finding hierarchy. Over half the results were already subtypes of _Injury of forearm;_ so the nested expression might seem a bit overboard. However, what if the presenting problem was [_Pain in forearm_](http://ontoserver.csiro.au/shrimp/?concept=444899003&system=http://snomed.info/sct&versionId=http://snomed.info/sct/32506021000036107/version/20180430). Constraining the diagnosis to just subtypes is only going to give us [two concepts](http://ontoserver.csiro.au/shrimp/ecl.html?q=%3C%20444899003|%20Pain%20in%20forearm%20|), neither of which is probably the desired diagnosis. However, using the ECL constraint above:

[<< 404684003 \| Clinical finding \| : 363698007 \|Finding site\| =](http://ontoserver.csiro.au/shrimp/ecl.html?q=%3C%3C%20404684003%20|%20Clinical%20finding%20|%20:%20363698007%20|Finding%20site|%20=%20%3C%3C(444899003|%20Pain%20in%20forearm%20|%20.%20363698007%20|Finding%20site|)) [<< (444899003\| Pain in forearm \| . 363698007 \|Finding site\|)](http://ontoserver.csiro.au/shrimp/ecl.html?q=%3C%3C%20404684003%20|%20Clinical%20finding%20|%20:%20363698007%20|Finding%20site|%20=%20%3C%3C(444899003|%20Pain%20in%20forearm%20|%20.%20363698007%20|Finding%20site|))

We get the same 500 or so concepts!

So what's the benefit to end users?

If the diagnosis is "fracture of ulna", a basic search for "frac of" is going to return over 1500 results, with the desired concept 54556006\| Fracture of ulna \| nowhere to be seen. But using our ECL, "fracture of ulna" appears in the top 4 results. (You can try the above search constraints out [here](http://run.plnkr.co/plunks/q5vkph/)).
