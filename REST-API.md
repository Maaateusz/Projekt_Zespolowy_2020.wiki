## URL: _http://localhost:8080_

## Ankieta: _/URL/​surveyService​/create
* POST Stworzenie całej ankiety z pytaniami
* Request:
```javascript
{
   "survey":{
      "name":"SurveyTest1",
      "description":"SurveyTest1 opis",
      "status":"open",
      "creationDate":"2021-01-07T18:31:33",
      "endDate":"2021-01-07T20:00:00"
   },
   "choices":[
      {
         "content":"Choice_single_1",
         "votes":[
            0,
            0,
            0
         ],
         "sum":0,
         "type":"single",
         "answers":[
            "Answer_1",
            "Answer_2",
            "Answer_3"
         ]
      },
      {
         "content":"Choice_multiple_1",
         "votes":[
            0,
            0,
            0
         ],
         "sum":0,
         "type":"multiple",
         "answers":[
            "Answer_1",
            "Answer_2",
            "Answer_3"
         ]
      }
   ],
   "ratings":[
      {
         "content":"Rating_1",
         "votes":[
            0,
            0,
            0,
            0,
            0,
            0
         ],
         "sum":0,
         "type":"stars",
         "value_max":6,
         "value_min":1
      }
   ],
   "scales":[
      {
         "content":"Scale_1",
         "votes":[
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
         ],
         "sum":0,
         "anchor_central":"Central",
         "anchor_left":"Left",
         "anchor_right":"Right",
         "value_max":10,
         "value_min":1
      }
   ],
   "sliders":[
      {
         "content":"Slider_1",
         "votes":[
            0,
            0
         ],
         "sum":0,
         "value_min":10,
         "value_max":20,
         "interval":10
      }
   ]
}
```

Response:
```javascript
{
    "survey": {
        "id": 24,
        "name": "SurveyTest1",
        "description": "SurveyTest1 opis",
        "status": "open",
        "creationDate": "2021-01-07T18:31:33",
        "endDate": "2021-01-07T20:00:00"
    },
    "guest": {
        "id": 2,
        "identifier": "0:0:0:0:0:0:0:1:21:PostmanRuntime/7.26.8"
    },
    "choices": [
        {
            "id": 25,
            "content": "Choice_single_1",
            "votes": [
                0,
                0,
                0
            ],
            "sum": 0,
            "answers": [
                "Answer_1",
                "Answer_2",
                "Answer_3"
            ],
            "type": "single"
        },
        {
            "id": 26,
            "content": "Choice_multiple_1",
            "votes": [
                0,
                0,
                0
            ],
            "sum": 0,
            "answers": [
                "Answer_1",
                "Answer_2",
                "Answer_3"
            ],
            "type": "multiple"
        }
    ],
    "ratings": [
        {
            "id": 27,
            "content": "Rating_1",
            "votes": [
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "sum": 0,
            "value_min": 1,
            "value_max": 6,
            "type": "stars"
        }
    ],
    "scales": [
        {
            "id": 28,
            "content": "Scale_1",
            "votes": [
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "sum": 0,
            "anchor_left": "Left",
            "anchor_right": "Right",
            "anchor_central": "Central",
            "value_min": 1,
            "value_max": 10
        }
    ],
    "sliders": [
        {
            "id": 29,
            "content": "Slider_1",
            "votes": [
                0,
                0
            ],
            "sum": 0,
            "value_min": 10,
            "value_max": 20,
            "interval": 10
        }
    ],
    "questions": {
        "Choice": 2,
        "Slider": 1,
        "Rating": 1,
        "Scale": 1
    }
}
```

## Głosowanie: _/URL/surveyService/vote
* Request
```javascript
{
    "id_survey": 24,
    "id_questions": [25, 26, 27, 28, 29],
    "id_answers": [[1], [1, 2], [1], [1], [1]]
}
```

* Response
```javascript
{
    "survey": {
        "id": 24,
        "name": "SurveyTest1",
        "description": "SurveyTest1 opis",
        "status": "open",
        "creationDate": "2021-01-07T18:31:33",
        "endDate": "2021-01-07T20:00:00"
    },
    "guest": {
        "id": 2,
        "identifier": "0:0:0:0:0:0:0:1:21:PostmanRuntime/7.26.8"
    },
    "choices": [
        {
            "id": 25,
            "content": "Choice_single_1",
            "votes": [
                0,
                2,
                0
            ],
            "sum": 2,
            "answers": [
                "Answer_1",
                "Answer_2",
                "Answer_3"
            ],
            "type": "single"
        },
        {
            "id": 26,
            "content": "Choice_multiple_1",
            "votes": [
                0,
                2,
                1
            ],
            "sum": 2,
            "answers": [
                "Answer_1",
                "Answer_2",
                "Answer_3"
            ],
            "type": "multiple"
        }
    ],
    "ratings": [
        {
            "id": 27,
            "content": "Rating_1",
            "votes": [
                0,
                2,
                0,
                0,
                0,
                0
            ],
            "sum": 2,
            "value_min": 1,
            "value_max": 6,
            "type": "stars"
        }
    ],
    "scales": [
        {
            "id": 28,
            "content": "Scale_1",
            "votes": [
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "sum": 2,
            "anchor_left": "Left",
            "anchor_right": "Right",
            "anchor_central": "Central",
            "value_min": 1,
            "value_max": 10
        }
    ],
    "sliders": [
        {
            "id": 29,
            "content": "Slider_1",
            "votes": [
                0,
                2
            ],
            "sum": 2,
            "value_min": 10,
            "value_max": 20,
            "interval": 10
        }
    ],
    "questions": {
        "Choice": 2,
        "Slider": 1,
        "Rating": 1,
        "Scale": 1
    }
}
```