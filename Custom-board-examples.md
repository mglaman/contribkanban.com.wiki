Boards are defined by some simple JSON.

This is the default JSON for boards.

````
[
        {
          name: 'backlog',
          label: 'Postponed',
          tag: '',
          category: '',
          statuses: [4, 16],
          parentIssue: ''
        },
        {
          name: 'active',
          label: 'Active',
          tag: '',
          category: '',
          statuses: [1],
          parentIssue: ''
        },
        {
          name: 'cnw',
          label: 'Needs Work',
          tag: '',
          category: '',
          statuses: [13],
          parentIssue: ''
        },
        {
          name: 'cnr',
          label: 'Needs Review',
          tag: '',
          category: '',
          statuses: [8],
          parentIssue: ''
        },
        {
          name: 'rtbc',
          label: 'Reviewed & Tested',
          tag: '',
          category: '',
          statuses: [14, 15],
          parentIssue: ''
        },
        {
          name: 'done',
          label: 'Fixed',
          tag: '',
          category: '',
          statuses: [2],
          parentIssue: ''
        }
]
````

Here's an example of Commerce Reports, which uses a [META] issue with child issues.
````
[
  {
    "category": "",
    "label": "4.0 beta3 done",
    "name": "releasePlanFixed",
    "parentIssue": "2481493",
    "statuses": [
      2,
      7
    ],
    "tag": ""
  },
  {
    "category": "",
    "label": "4.0 beta3 plan",
    "name": "releasePlan",
    "parentIssue": "2481493",
    "statuses": [
      1,
      4,
      8,
      13,
      14,
      16
    ],
    "tag": ""
  },
  {
    "category": "1",
    "label": "Backlog: Bugs",
    "name": "bugs",
    "parentIssue": "",
    "statuses": [
      1,
      4,
      8,
      13,
      14,
      16
    ],
    "tag": ""
  },
  {
    "category": "3",
    "label": "Backlog: Feature requests",
    "name": "features",
    "parentIssue": "",
    "statuses": [
      1,
      4,
      8,
      13,
      14,
      16
    ],
    "tag": ""
  },
  {
    "category": "4",
    "label": "Backlog: Support",
    "name": "support",
    "parentIssue": "",
    "statuses": [
      1,
      4,
      8,
      13,
      14,
      16
    ],
    "tag": ""
  }
]
````