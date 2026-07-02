Checkpoint 1
What data type is each value in assistant-profile.json?
student_name: string
grade_level: number
favorite_subject: string
uses_voice_mode: boolean
daily_study_minutes: number

Checkpoint 2
Did jq change the meaning of the JSON? No
What did jq change? The format
Why is pretty-printed JSON easier for humans to read? It's structured so that your eyes can percieve the order of things better

Checkpoint 3
Why might an API send compact JSON instead of pretty JSON? Compact JSON takes up less space.
Is compact JSON different data, or just different formatting? It's the same data
Which version would you rather debug: pretty or compact? Pretty.

Checkpoint 4
What does [0] mean? The first index in a list.
Why is the first item not [1]? Computers start counting at 0.
What command would show the second favorite tool? jq .favorite_tools[1] assistant-profile.json

Checkpoint 5
What is the difference between jq .student_name and jq -r .student_name? -r gives the raw text of the value in student_name
Why might raw output be useful in a shell script? The first command returns the value as a string, while the second command formats it just as text. It's useful when you only want the text.

Checkpoint 6
What does nesting mean in JSON? Putting objects in each other.
Why does .preferences.response_style need two names separated by a dot? It shows the object preferences' value, response_style.
What command would extract only max_answer_length? .preferences.max_answer_length

Checkpoint 7
Which mistake gave you the clearest error message? Having an array with {} instead of []. It said an object must have key value pairs.
Which mistake gave you the most confusing error message? Having a ' instead of a " have a weird message with U+0000 must be escaped or something.
Why do computers reject JSON that humans can still sort of understand? Computers use the syntax to recognize and process it correctly, so the syntax needs to be correct.

Checkpoint 8
What does your robot JSON describe? A robot's status
Which fields are strings? robot-id, current-location, and last-command-received
Which fields are numbers? battery-percentage
Which fields are booleans? online-status
Where did you use an array? The list of active tasks.
Where did you use nesting? The sensor readings
Which file is easier to read: robot-status.json, robot-status-pretty.json, or robot-status-compact.json? The pretty json
Which file looks most like what might be sent across a network? The compact json
