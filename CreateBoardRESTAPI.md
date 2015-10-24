## Create a Board REST API

[ POST /gravity/spring/board ]

**Body:**

	{
	   "name":"Membership Demo",
	   "templates":{
	      "Member":"member"
	   },
	   "phases":{
	      "new":{
		 "name":"New Members",
		 "description":"",
		 "index":1
	      },
	      "current":{
		 "name":"Current Members",
		 "description":"",
		 "index":2
	      },
	      "lapsed":{
		 "name":"Lapsed Members",
		 "description":"",
		 "index":3
	      },
	      "cancelled":{
		 "name":"Cancelled Members",
		 "description":"",
		 "index":4
	      },
	      "archive":{
		 "name":"Archived Members",
		 "description":"",
		 "index":5
	      }
	   }
	}