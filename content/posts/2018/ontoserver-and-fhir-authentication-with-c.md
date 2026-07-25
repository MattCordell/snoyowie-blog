---
_edit_last: "1"
_oembed_9dd262302f318029de8ca9948ca0c967: '{{unknown}}'
_oembed_85c4db38a339ef69c2b0cbef3f16b184: '{{unknown}}'
_oembed_297cc57be3cb6a57c63a8baa1f7ddb5f: '{{unknown}}'
_oembed_783d899927ba9b8aff7a8bdcf655723a: '{{unknown}}'
_syntaxhighlighter_encoded: "1"
_wpcom_is_markdown: "1"
author: Matt Cordell
categories:
  - uncategorised
date: "2018-04-21T11:00:14+00:00"
guid: http://snoyowie.com/?p=828
parent_post_id: null
post_id: "828"
tags:
  - c#
  - fhir
  - ontoserver
title: Ontoserver and FHIR authentication with C#
url: /2018/04/ontoserver-and-fhir-authentication-with-c/

---
Last week during the NCTS Connectathon, I was connecting to the CSIRO's [public Ontoserver](https://ontoserver.csiro.au/). Afterwards, I tried connecting to [the NTS](https://www.healthterminologies.gov.au/specs/v2/national-services/nts) and remembered that it requires authentication. The [NCTS documentation](https://www.healthterminologies.gov.au/specs/v2/national-services/api-security) along with accompanying postman collection is helpful, so let's see how we can do it in C#. The authentication endpoint for NTS is not the same as the FHIR endpoint. So you'll need to connect with [RestSharp](http://restsharp.org/) (or similar).

\[csharp\]

System.Net.ServicePointManager.SecurityProtocol = System.Net.SecurityProtocolType.Tls12;
var authClient = new RestClient("https://api.healthterminologies.gov.au/oauth2/token");
var request = new RestRequest(Method.POST);
request.AddHeader("cache-control", "no-cache");
request.AddHeader("content-type", "application/x-www-form-urlencoded");
request.AddQueryParameter("grant\_type", "client\_credentials");

// Request Token, via request body
request.AddQueryParameter("client\_id", "35e...f73");
request.AddQueryParameter("client\_secret", "cbf...d9b");

IRestResponse response = authClient.Execute(request);
var resp = JsonConvert.DeserializeObject<Dictionary<string, string>>(response.Content);

access\_token = resp\["access\_token"\]
\[/csharp\]

Note: it's important to set the security protocol. Otherwise, the server will not accept requests.

Also, I like sending the request token client Id and secret as query parameters, but you can also use a Basic Authentication header:

\[csharp\]

//Request Token, via Basic Auth header
var authtoken = Convert.ToBase64String(Encoding.UTF8.GetBytes("35e...f73:cbf...d9b"));
request.AddHeader("authorization", "Basic " + authtoken);
\[/csharp\]

So getting the Authorisation Token is probably easy enough if you've worked with Oauth before, but how do we authenticate our FHIR API calls? There's some advice on Github, [here](https://github.com/ewoutkramer/fhir-net-api/issues/76) and [here](https://github.com/ewoutkramer/fhir-net-api/issues/195). You need to add authorisation to the header for each call. The value for the Bearer token, being the access\_token acquired above.

\[csharp\]

fhirClient.OnBeforeRequest += (object sender, BeforeRequestEventArgs e) =>
{
e.RawRequest.Headers.Add("Authorization", @"Bearer eyJ0e-...-xkcd");
};

\[/csharp\]

The authentication response also gives you refresh token, I'm not sure what to do with that [but don't appear to be alone](https://stackoverflow.com/questions/3487991/why-does-oauth-v2-have-both-access-and-refresh-tokens). Either way, you'll have to monitor the expiry of the access\_token and renew as required.
