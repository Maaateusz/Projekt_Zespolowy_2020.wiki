## URL: _http://localhost:8080_

## Ankieta: _/URL/survey_
* POST _/create_ tworzenie całej ankiety z pytaniami
req: JSON 
```javascript
{
    "survey": {
        "name": "SurveyService",
        "description": "SurveyService",
        "status": "open",
        "creationDate": "2012-01-01T11:23:33",
        "endDate": "2032-01-01T00:02:00"
    },
    "guest": {
        "identifier": "21d1$#eSurveyService"
    },
    "choices": [],
    "ratings": [],
    "scales": [
        {
            "content": "Scale_SurveyService",
            "votes": [
                100,
                20,
                3
            ],
            "anchor_central": "C",
            "anchor_left": "L",
            "anchor_right": "R",
            "value_max": 10,
            "value_min": 1
        }
    ],
    "sliders": [
        {
            "content": "Slider_SurveyService",
            "votes": [
                100,
                20,
                3
            ],
            "sum": 123,
            "value_min": 55,
            "value_max": 110,
            "interval": 55
        },
        {
            "content": "Slider2_SurveyService",
            "votes": [
                100,
                20,
                3
            ],
            "sum": 123,
            "value_min": 55,
            "value_max": 110,
            "interval": 55
        }
    ]
}
```
resp: JSON to samo co zostało wysłane w req ale z polami id i questions
```javascript
{
    "survey": {
        "id": 12,
        "name": "SurveyService",
        "description": "SurveyService",
        "status": "open",
        "creationDate": "2012-01-01T11:23:33",
        "endDate": "2032-01-01T00:02:00"
    },
    "guest": {
        "id": 13,
        "identifier": "21d1$#eSurveyService"
    },
    "choices": [],
    "ratings": [],
    "scales": [
        {
            "id": 14,
            "content": "Scale_SurveyService",
            "votes": [
                100,
                20,
                3
            ],
            "sum": null,
            "anchor_left": "L",
            "anchor_right": "R",
            "anchor_central": "C",
            "value_min": 1,
            "value_max": 10
        }
    ],
    "sliders": [
        {
            "id": 15,
            "content": "Slider_SurveyService",
            "votes": [
                100,
                20,
                3
            ],
            "sum": 123,
            "value_min": 55,
            "value_max": 110,
            "interval": 55
        },
        {
            "id": 16,
            "content": "Slider2_SurveyService",
            "votes": [
                100,
                20,
                3
            ],
            "sum": 123,
            "value_min": 55,
            "value_max": 110,
            "interval": 55
        }
    ],
    "questions": {
        "Choice": 0,
        "Slider": 2,
        "Rating": 0,
        "Scale": 1
    }
}
```

* POST _/add_ stworzenie i dodanie do bazy danych ankiety
req: JSON 
```javascript
{
    "name": "Moja Ankieta",
    "description": "opis ankiety",
    "status": "open",
    "creationDate": "2015-01-01T11:23:33",
    "endDate": "2020-01-01T00:02:00"
}
```
resp: JSON
```javascript
{
    "id": 17,
    "name": "Moja Ankieta",
    "description": "opis ankiety",
    "status": "open",
    "creationDate": "2015-01-01T11:23:33",
    "endDate": "2020-01-01T00:02:00"
}
```

* GET _/getAll_
* GET _/get/{id}_ 
* GET _/getSorted/{number}_ 
* POST _/update_
* GET _/delete/{id}_


## Gość: _/URL/guest_
* POST _/add_
* GET _/getAll_ 
* GET _/get/{id}_ 
* POST _/update_ 
* GET _/delete/{id}_

## Pytanie Suwak: _/URL/question/slider/_
* POST _/add_
* GET _/getAll_ 
* GET _/get/{id}_ 
* POST _/update_ 
* GET _/delete/{id}_

## Pytanie Skala: _/URL/question/scale/_
* POST _/add_
* GET _/getAll_ 
* GET _/get/{id}_ 
* POST _/update_ 
* GET _/delete/{id}_

## Pytanie Ocena: _/URL/question/rating/_
* POST _/add_
* GET _/getAll_ 
* GET _/get/{id}_ 
* POST _/update_ 
* GET _/delete/{id}_

## Pytanie Wybór: _/URL/question/choice/_
* POST _/add_
* GET _/getAll_ 
* GET _/get/{id}_ 
* POST _/update_ 
* GET _/delete/{id}_






















req: 
```javascript

```
resp:
```javascript

```

