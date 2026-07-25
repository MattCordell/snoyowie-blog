---
_edit_last: "1"
author: Matt Cordell
categories:
  - programming
date: "2014-02-01T03:27:37+00:00"
fsb_show_social: "0"
fsb_social_twitter: "0"
guid: http://www.snoyowie.com/Blog/?p=326
parent_post_id: null
post_id: "326"
tags:
  - programming
  - python
  - scripting
title: Today I learnt Python (kind of)
url: /2014/02/today-i-learnt-python-kind-of/

---
I've been wanting to learn a scripting language for a while as it seemed like it might be a useful skill. So I planned to get around to it this year and was tossing up between Perl, Python and JavaScript (each for various reasons). Yesterday I needed to a set of test scripts, based on a some test cases in a simple simple spreadsheet. The tests are all very samey, and normally I'd create the scripts by

1. Writing the boilerplate text ([TestNG](http://testng.org/doc/index.html) XML)
1. Run some fairly simple concatenation/substitution functions in Excel, to populate the the boilerplate for each test case.
1. Create the 6 files.
1. Copy+Paste the generated XML into the appropriate files, while toggling various filters.
1. Hope I don't have to do it again soon. <sigh/>

The quantity of tests cases (~180) wasn't a problem. It was the need to shuffle text from one place to another, and the likelihood that new use cases would want to be introduced periodically. So I thought, time to give Python a try...

I'd read a lot of [positive things](http://neverworkintheory.org/2014/01/29/stefik-siebert-syntax.html) about Python, so was looking forward to seeing what it was all about. I already use [Notepad++](http://notepad-plus-plus.org/), so that was my (initial...) IDE. I knew I needed to read and write to a file and do some string handling so I skipped the manual and went straight to this [random tutorial](http://www.afterhoursprogramming.com/tutorial/Python/Overview/) that seemed to cover the basics, and a solution was coming together quite quickly. I'll admit, it's a pretty simple language. Except there's two things I wasn't a fan of.

- Absence of line delimiters
- Absence of braces

The delimiters, isn't so bad. In face I think you can still drop semi-colons, they're just not necessary. But in place of braces, Python uses indentation. That is a block of code - be it a function, loop whatever - is only identified by it's [level of indentation](http://docs.python.org/release/2.5.1/ref/indentation.html) relative to everything else. Now as [this article](http://www.secnetix.de/~olli/Python/block_indentation.hawk) points out - I'd normally do this anyway, but there is something reassuring seeing a couple of braces. But getting out of the comfort zone is part of the fun of trying something new. I settled on using tabs (although I know it's not ideal) and within a couple of hours (and numerous looks at [Stack Overflow](http://stackoverflow.com/questions/tagged/python)) thought I was about done.

Then came the debugging... For some reason, my script would only generate 1 of the 6 files I needed. And I spent way too long trying to work out why. Generation of the 6 files shared 100% of the same code, so I eventually look to [IDLE](http://docs.python.org/2/library/idle.html) got my error message that way:

utf8' codec can't decode byte 0xa0

So, my source data had some non-breaking spaces in it, that weren't getting encoded/decoded properly. I easily fixed the problem now I knew it was an encoding issue, and the script ran without trouble. (Though I've still got an encoding issue in my new script files, to resolve...) But I generate new scripts in about 3 seconds, if new test cases are required. So while I'm not an expert, I now know I can use Python for tasks like this in future.
