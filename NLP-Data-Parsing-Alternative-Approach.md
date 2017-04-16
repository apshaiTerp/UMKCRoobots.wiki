# Roobot - Python NLP Data Parsing

This is a brief description on using Python Parser Package to process NLP Data.

## Overview

We have tried different ways of tackling the NLP data parsing part and decided to use Natty Engine in Java in the end.
However, there are some neat python packages that can be used to process NLP data as well!
Some examples : [NLTK](http://www.nltk.org/), [spaCy](https://spacy.io/) 

Here, a simple data parse is performed by Parser Package.
The following shows a similar JSON output got from Python as the one from the REST API.

```
[
    {
        "origEmailID": 6,
        "hostUserID": 1,
        "date": "04/15/2017",
        "time": "20:05:02",
        "meetWithAddress": "bjctgc@mail.umkc.edu",
        "subject": "Let's Get Together, Yeah Yeah Yeah"
    },
    {
        "origEmailID": 6,
        "hostUserID": 1,
        "date": "04/16/2017",
        "time": "20:05:02",
        "meetWithAddress": "bjctgc@mail.umkc.edu",
        "subject": "Let's Get Together, Yeah Yeah Yeah"
    }
]
```