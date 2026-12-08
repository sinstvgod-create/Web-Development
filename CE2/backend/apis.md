API	Method	Body required?

/api/auth/login	POST	Yes — email, password

/api/profile	GET	No

/api/plan/generate	POST	Depends on controller

/api/plan/workout	GET	No

/api/plan/diet	GET	No

/api/plan/next	GET	No

/api/workouts/log	POST	Yes — exerciseId, sets, reps, weight

/api/workouts/history	GET	No

/api/workouts/today	GET	No

/api/exercises	GET	No

/api/progress	Not confirmed	Depends on route definitions

1. Generate personalized workout and diet plans
POST
Generate Plan

URL

https://overload-backend-bmgr.onrender.com/api/plan/generate

Body: None

Authorization: Bearer Token — your JWT

Expected response: 200 OK
{
  "success": true,
  "message": "Personalized plan generated successfully",
  "workoutPlan": {},
  "dietPlan": {}
}


The objects shown are placeholders; the real response contains generated plan data.

2. Get workout plan
GET
Workout Plan

https://overload-backend-bmgr.onrender.com/api/plan/workout

Body: None

Authorization: Bearer Token

Expected: 200 OK, containing success and workoutPlan.

3. Get diet plan
GET
Diet Plan

https://overload-backend-bmgr.onrender.com/api/plan/diet

Body: None

Authorization: Bearer Token

Expected: 200 OK, containing success and dietPlan.

4. Get next progression target
GET
Next Target

https://overload-backend-bmgr.onrender.com/api/plan/next

Body: None

Authorization: Bearer Token

Expected: 200 OK. If no progression exists, the controller returns:
{
  "success": true,
  "nextTarget": null,
  "message": "No progression target available yet"
}
