---
_edit_last: "1"
_syntaxhighlighter_encoded: "1"
_wp_old_date: "2018-04-07"
_wp_old_slug: 3-approaches-to-fhir-value-set-expansion
_wpcom_is_markdown: "1"
author: Matt Cordell
categories:
  - programming
  - terminology
date: "2018-03-20T11:00:19+00:00"
guid: http://snoyowie.com/?p=775
parent_post_id: null
post_id: "775"
tags:
  - c#
  - fhir
  - refsets
  - snomed-ct
title: Exploring FHIR value set expansion in .Net
url: /2018/03/exploring-fhir-value-set-expansion-in-net/

---
There's a few ways to work with a FHIR terminology server in C#. My goal in these examples is to find a code (and return the preferred term) with the term "inr" from the SNOMED CT-AU refset [1072351000168102](http://ontoserver.csiro.au/shrimp/?concept=1072351000168102&system=http://snomed.info/sct&versionId=http://snomed.info/sct/32506021000036107/version/20180331). For all these, I'll be using the same endpoint:

```
[csharp]
const string Endpoint = "https://ontoserver.csiro.au/stu3-latest";
const string ValueSetURL= "http://snomed.info/sct?fhir_vs=refset/1072351000168102";
[/csharp]
```

Since it's a REST service, [RestSharp](http://restsharp.org/) seems like a reasonable start.

```
[csharp]
var client = new RestClient(Endpoint);
var request = new RestRequest("/ValueSet/$expand", Method.GET);
request.AddQueryParameter("url", ValueSetURL);
request.AddQueryParameter("filter", "inr");
var response = client.Execute(request).Content;

var result = JsonConvert.DeserializeObject<ValueSet>(response);
Console.WriteLine(result.expansion.contains.FirstOrDefault().display);
[/csharp]
```

Simple enough. Although to deserialise the JSON response a [custom ValueSet class](https://gist.github.com/MattCordell/07d65b29f77e58bd40526d69dbbcc92b) needs to be created.

Alternatively, there's the official [FHIR.Net API](https://github.com/ewoutkramer/fhir-net-api). There's a couple of way to achieve the same thing.

```
[csharp]
var client = new FhirClient(Endpoint);
var filter = new FhirString("inr");
var url = new FhirUri(ValueSetURL);
var result = client.ExpandValueSet(url, filter);
Console.WriteLine(result.Expansion.Contains.FirstOrDefault().Display);
[/csharp]
```

This is much the same as the first example. But there is no need for creating custom classes. The client, this time, is a specific FhirClient. The ExpandValueSet() handles the REST call and returns an HL7.Fhir.Model.ValueSet object.

Alternatively, you can use `TypeOperation<T>()`. The example below does the same as those above, but this approach supports a range of other parameters being passed through with the call.

```
[csharp]
var client = new FhirClient(Endpoint);
var parameters = new Parameters
    {
        Parameter = new List&lt;Parameters.ParameterComponent&gt;
         {
          new Parameters.ParameterComponent
          {
            Name = "identifier",
            Value = new FhirUri(ValueSetURL)
          },
          new Parameters.ParameterComponent
          {
            Name = "filter",
            Value = new FhirString("inr")
          }
         }
    };

var result = (ValueSet)client.TypeOperation&lt;ValueSet&gt;("expand",parameters);
Console.WriteLine(result.Expansion.Contains.FirstOrDefault().Display);
[/csharp]
```

I had originally tried deserialising my RestSharp responses to HL7.Fhir.model.ValueSet, but it's not possible (at least in any simple way). Using the official FHIR API for .Net is certainly far easier, but it's important to go all the way and use it's built-in REST functionality too.

\[Code available - [https://gist.github.com/MattCordell/32f3c62b4e66bd1ecb17b65f2f498acb](https://gist.github.com/MattCordell/32f3c62b4e66bd1ecb17b65f2f498acb) \]
