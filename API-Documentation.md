### Board Call

GET http://gravitydemo.devcentre.org/gravity/spring/board/{boardid}

{
   "path": "/board/membership-demo",
   "id": "membership-demo",
   "name": "Membership Demo",
   "roles":    {
      "demo": "WRITE",
      "system": "WRITE",
      "pharrison": "ADMIN",
      "peter.harrison": "ADMIN",
      "peter": "ADMIN",
      "administrators": "ADMIN"
   },
   "templates": {"Member": "member"},
   "phases":    {
      "new":       {
         "path": "/board/membership-demo/phases/new",
         "id": "new",
         "name": "New Members",
         "description": "",
         "index": 1,
         "cards": 2
      },
      "cancelled":       {
         "path": "/board/membership-demo/phases/cancelled",
         "id": "cancelled",
         "name": "Cancelled Members",
         "description": "",
         "index": 4,
         "cards": null
      },
      "current":       {
         "path": "/board/membership-demo/phases/current",
         "id": "current",
         "name": "Current Members",
         "description": "",
         "index": 2,
         "cards": 3
      },
      "archive":       {
         "path": "/board/membership-demo/phases/archive",
         "id": "archive",
         "name": "Archived Members",
         "description": "",
         "index": 5,
         "cards": 3
      },
      "lapsed":       {
         "path": "/board/membership-demo/phases/lapsed",
         "id": "lapsed",
         "name": "Lapsed Members",
         "description": "",
         "index": 3,
         "cards": 0
      }
   },
   "filters": {"overdue-subs":    {
      "path": "/board/membership-demo/filters/overdue-subs",
      "id": "overdue-subs",
      "name": "Overdue Subs",
      "expression": "",
      "owner": null,
      "access": null,
      "conditions": [      {
         "fieldName": "member_expiry_date",
         "operation": "LESSTHAN",
         "value": "today-1",
         "path": "/board/membership-demo/filters/overdue-subs/conditions/collection-element",
         "conditionType": null
      }]
   }},
   "views":    {
      "membership-details":       {
         "path": "/board/membership-demo/views/membership-details",
         "id": "membership-details",
         "name": "Membership Details",
         "owner": null,
         "access": null,
         "fields":          {
            "lastname":             {
               "path": "/board/membership-demo/views/membership-details/fields/lastname",
               "id": "lastname",
               "name": "lastname",
               "length": 50,
               "index": 2
            },
            "member_expiry_date":             {
               "path": "/board/membership-demo/views/membership-details/fields/member_expiry_date",
               "id": "member_expiry_date",
               "name": "member_expiry_date",
               "length": 50,
               "index": 5
            },
            "firstname":             {
               "path": "/board/membership-demo/views/membership-details/fields/firstname",
               "id": "firstname",
               "name": "firstname",
               "length": 50,
               "index": 1
            },
            "member_status":             {
               "path": "/board/membership-demo/views/membership-details/fields/member_status",
               "id": "member_status",
               "name": "member_status",
               "length": 50,
               "index": 4
            },
            "member_plan":             {
               "path": "/board/membership-demo/views/membership-details/fields/member_plan",
               "id": "member_plan",
               "name": "member_plan",
               "length": 50,
               "index": 3
            }
         }
      },
      "contact-details":       {
         "path": "/board/membership-demo/views/contact-details",
         "id": "contact-details",
         "name": "Contact Details",
         "owner": null,
         "access": null,
         "fields":          {
            "mobilephone":             {
               "path": "/board/membership-demo/views/contact-details/fields/mobilephone",
               "id": "mobilephone",
               "name": "mobilephone",
               "length": 50,
               "index": 3
            },
            "email":             {
               "path": "/board/membership-demo/views/contact-details/fields/email",
               "id": "email",
               "name": "email",
               "length": 50,
               "index": 5
            },
            "lastname":             {
               "path": "/board/membership-demo/views/contact-details/fields/lastname",
               "id": "lastname",
               "name": "lastname",
               "length": 50,
               "index": 2
            },
            "firstname":             {
               "path": "/board/membership-demo/views/contact-details/fields/firstname",
               "id": "firstname",
               "name": "firstname",
               "length": 50,
               "index": 1
            },
            "homephone":             {
               "path": "/board/membership-demo/views/contact-details/fields/homephone",
               "id": "homephone",
               "name": "homephone",
               "length": 50,
               "index": 4
            }
         }
      }
   }
}